library(plotly)
library(tidyverse)

avg_math_by_sex <- bigclass %>% 
  group_by(sex) %>% 
  summarise(avg_math = mean(Math, na.rm = TRUE))

p_math_by_sex_bar <- plot_ly(avg_math_by_sex, x = ~sex, y = ~avg_math, type = 'bar',
                           marker = list(color = c('#D55E00', '#009E73'), line = list(color = 'white', width = 1)))

p_math_by_sex_bar <- p_math_by_sex_bar %>% layout(
  title = list(text = 'Average Math Score by Sex', font = list(size = 20, color = 'black')),
  xaxis = list(title = list(text = 'Sex', font = list(size = 18)), tickfont = list(size = 14), zeroline = FALSE),
  yaxis = list(title = list(text = 'Average Math Score', font = list(size = 18)), tickfont = list(size = 14), zeroline = FALSE),
  plot_bgcolor = 'white', paper_bgcolor = 'white'
)

htmlwidgets::saveWidget(p_math_by_sex_bar, file = "media/plots/math_score_by_sex_bar_chart.html", selfcontained = TRUE)
