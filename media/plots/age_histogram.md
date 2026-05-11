library(plotly)

p_age_histogram <- plot_ly(bigclass, x = ~age, type = "histogram",
                         marker = list(color = '#0072B2', line = list(color = 'white', width = 1)))

p_age_histogram <- p_age_histogram %>% layout(
  title = list(text = 'Distribution of Age', font = list(size = 20, color = 'black')),
  xaxis = list(title = list(text = 'Age', font = list(size = 18)), tickfont = list(size = 14), zeroline = FALSE),
  yaxis = list(title = list(text = 'Frequency', font = list(size = 18)), tickfont = list(size = 14), zeroline = FALSE),
  plot_bgcolor = 'white', paper_bgcolor = 'white'
)

htmlwidgets::saveWidget(p_age_histogram, file = "media/plots/age_histogram.html", selfcontained = TRUE)
