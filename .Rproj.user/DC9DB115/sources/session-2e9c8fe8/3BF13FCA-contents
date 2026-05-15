library(shiny)
library(tidyverse)
library(plotly)
library(scales)
library(shinythemes)
library(leaflet)
library(randomForest)
library(caret)

housing <- read.csv("../data/raw/Melbourne_housing_FULL.csv")

housing_clean <- housing %>%
  mutate(
    Distance = as.numeric(Distance),
    Price = as.numeric(Price),
    Lattitude = as.numeric(Lattitude),
    Longtitude = as.numeric(Longtitude),
    Type = recode(Type, "h" = "House", "t" = "Townhouse", "u" = "Unit")
  ) %>%
  filter(
    !is.na(Price),
    !is.na(Distance),
    !is.na(Regionname),
    !is.na(Lattitude),
    !is.na(Longtitude),
    Regionname != "#N/A"
  )

model_data <- housing_clean %>%
  select(Price, Rooms, Distance, Bathroom, Car, Landsize, BuildingArea, YearBuilt, Type, Regionname) %>%
  na.omit()

set.seed(123)
train_index <- createDataPartition(model_data$Price, p = 0.8, list = FALSE)

train_data <- model_data[train_index, ]
test_data <- model_data[-train_index, ]

rf_model <- randomForest(
  Price ~ .,
  data = train_data,
  ntree = 100,
  importance = TRUE
)

predictions <- predict(rf_model, test_data)

results <- data.frame(
  Actual = test_data$Price,
  Predicted = predictions
)

rmse <- sqrt(mean((results$Actual - results$Predicted)^2))
mae <- mean(abs(results$Actual - results$Predicted))

ui <- navbarPage(
  "Melbourne Property Investment Intelligence Dashboard",
  theme = shinytheme("cerulean"),

  tabPanel(
    "Overview",
    sidebarLayout(
      sidebarPanel(
        selectInput(
          "region",
          "Select Region:",
          choices = c("All", sort(unique(housing_clean$Regionname))),
          selected = "All"
        ),

        sliderInput(
          "priceRange",
          "Select Price Range:",
          min = min(housing_clean$Price, na.rm = TRUE),
          max = max(housing_clean$Price, na.rm = TRUE),
          value = c(300000, 2000000),
          step = 50000
        )
      ),

      mainPanel(
        fluidRow(
          column(3, wellPanel(h4("Average Price"), textOutput("avgPrice"))),
          column(3, wellPanel(h4("Total Properties"), textOutput("totalProperties"))),
          column(3, wellPanel(h4("Average Distance"), textOutput("avgDistance"))),
          column(3, wellPanel(h4("Median Price"), textOutput("medianPrice")))
        ),

        br(),
        plotlyOutput("pricePlot"),
        h4("Insight"),
        p("Most Melbourne properties are concentrated in the lower to mid-price range, while high-value luxury properties appear less frequently.")
      )
    )
  ),

  tabPanel(
    "Market Analysis",
    fluidPage(
      br(),
      plotlyOutput("distancePlot"),
      h4("Insight"),
      p("The trend line shows that properties located farther from Melbourne CBD generally have lower prices, although property type and suburb location also influence value.")
    )
  ),

  tabPanel(
    "Suburb Insights",
    fluidPage(
      br(),
      plotlyOutput("suburbPlot"),
      h4("Insight"),
      p("The suburb ranking highlights premium locations based on median property price. This helps identify higher-value areas within the selected region and price range.")
    )
  ),

  tabPanel(
    "Property Type Analysis",
    fluidPage(
      br(),
      plotlyOutput("typeBoxPlot"),
      br(),
      plotlyOutput("typeBarPlot"),
      h4("Insight"),
      p("Houses generally show higher prices and greater variation, while units are usually more affordable. Townhouses often sit between houses and units.")
    )
  ),

  tabPanel(
    "Map View",
    fluidPage(
      br(),
      leafletOutput("propertyMap", height = 650),
      h4("Insight"),
      p("The map shows the geographic distribution of property prices across Melbourne. Darker markers represent higher-priced properties.")
    )
  ),

  tabPanel(
    "ML Model Insights",
    fluidPage(
      br(),

      fluidRow(
        column(4, wellPanel(h4("Model Used"), strong("Random Forest Regression"))),
        column(4, wellPanel(h4("RMSE"), textOutput("rmseText"))),
        column(4, wellPanel(h4("MAE"), textOutput("maeText")))
      ),

      br(),

      plotlyOutput("actualPredictedPlot"),

      h4("Insight"),
      p("The Random Forest model predicts property prices using property characteristics such as rooms, distance from CBD, land size, building area, year built, property type, and region. The Actual vs Predicted plot shows that the model performs best for common mid-range properties, while luxury properties are harder to predict due to greater variation.")
    )
  )
)

server <- function(input, output) {

  filtered_data <- reactive({
    data <- housing_clean

    if (input$region != "All") {
      data <- data %>%
        filter(Regionname == input$region)
    }

    data %>%
      filter(
        Price >= input$priceRange[1],
        Price <= input$priceRange[2]
      )
  })

  output$avgPrice <- renderText({
    paste0("$", comma(round(mean(filtered_data()$Price, na.rm = TRUE))))
  })

  output$totalProperties <- renderText({
    comma(nrow(filtered_data()))
  })

  output$avgDistance <- renderText({
    paste0(round(mean(filtered_data()$Distance, na.rm = TRUE), 1), " km")
  })

  output$medianPrice <- renderText({
    paste0("$", comma(round(median(filtered_data()$Price, na.rm = TRUE))))
  })

  output$pricePlot <- renderPlotly({
    p <- ggplot(filtered_data(), aes(x = Price)) +
      geom_histogram(bins = 40, fill = "steelblue", color = "white") +
      scale_x_continuous(labels = comma) +
      labs(
        title = "Distribution of Property Prices",
        x = "Property Price",
        y = "Count"
      ) +
      theme_minimal()

    ggplotly(p)
  })

  output$distancePlot <- renderPlotly({
    p <- ggplot(filtered_data(), aes(x = Distance, y = Price, color = Type)) +
      geom_point(alpha = 0.3, size = 1.5) +
      geom_smooth(method = "lm", se = FALSE, color = "black") +
      scale_y_continuous(labels = comma) +
      labs(
        title = "Distance from CBD vs Property Price",
        x = "Distance from CBD (km)",
        y = "Property Price",
        color = "Property Type"
      ) +
      theme_minimal()

    ggplotly(p)
  })

  output$suburbPlot <- renderPlotly({
    suburb_data <- filtered_data() %>%
      group_by(Suburb) %>%
      summarise(
        median_price = median(Price, na.rm = TRUE),
        .groups = "drop"
      ) %>%
      arrange(desc(median_price)) %>%
      slice_head(n = 10)

    p <- ggplot(suburb_data, aes(x = reorder(Suburb, median_price), y = median_price)) +
      geom_col(fill = "darkgreen") +
      coord_flip() +
      scale_y_continuous(labels = comma) +
      labs(
        title = "Top 10 Most Expensive Suburbs",
        x = "Suburb",
        y = "Median Property Price"
      ) +
      theme_minimal()

    ggplotly(p)
  })

  output$typeBoxPlot <- renderPlotly({
    p <- ggplot(filtered_data(), aes(x = Type, y = Price, fill = Type)) +
      geom_boxplot() +
      scale_y_continuous(labels = comma) +
      labs(
        title = "Property Price Distribution by Type",
        x = "Property Type",
        y = "Property Price",
        fill = "Type"
      ) +
      theme_minimal()

    ggplotly(p)
  })

  output$typeBarPlot <- renderPlotly({
    type_summary <- filtered_data() %>%
      group_by(Type) %>%
      summarise(
        median_price = median(Price, na.rm = TRUE),
        .groups = "drop"
      )

    p <- ggplot(type_summary, aes(x = Type, y = median_price, fill = Type)) +
      geom_col() +
      scale_y_continuous(labels = comma) +
      labs(
        title = "Median Property Price by Type",
        x = "Property Type",
        y = "Median Property Price"
      ) +
      theme_minimal()

    ggplotly(p)
  })

  output$propertyMap <- renderLeaflet({
    map_data <- filtered_data() %>%
      sample_n(min(1000, nrow(filtered_data())))

    pal <- colorNumeric(
      palette = "YlOrRd",
      domain = map_data$Price
    )

    leaflet(map_data) %>%
      addTiles() %>%
      addCircleMarkers(
        lng = ~Longtitude,
        lat = ~Lattitude,
        radius = 4,
        color = ~pal(Price),
        stroke = FALSE,
        fillOpacity = 0.7,
        popup = ~paste0(
          "<b>Suburb:</b> ", Suburb,
          "<br><b>Price:</b> $", comma(Price),
          "<br><b>Type:</b> ", Type,
          "<br><b>Rooms:</b> ", Rooms,
          "<br><b>Distance:</b> ", Distance, " km"
        )
      ) %>%
      addLegend(
        "bottomright",
        pal = pal,
        values = ~Price,
        title = "Property Price",
        labFormat = labelFormat(prefix = "$", big.mark = ",")
      )
  })

  output$rmseText <- renderText({
    paste0("$", comma(round(rmse)))
  })

  output$maeText <- renderText({
    paste0("$", comma(round(mae)))
  })

  output$actualPredictedPlot <- renderPlotly({
    p <- ggplot(results, aes(x = Actual, y = Predicted)) +
      geom_point(alpha = 0.5, color = "darkred") +
      geom_abline(slope = 1, intercept = 0, color = "blue", linetype = "dashed") +
      scale_x_continuous(labels = comma) +
      scale_y_continuous(labels = comma) +
      labs(
        title = "Actual vs Predicted Property Prices",
        x = "Actual Property Price",
        y = "Predicted Property Price"
      ) +
      theme_minimal()

    ggplotly(p)
  })
}

shinyApp(ui = ui, server = server)
