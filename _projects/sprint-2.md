---
title: "Design Sprint 2: Visualizing Carbon Emissions Across the World"
excerpt: "Data visualization · An analytical dashboard and a persuasive quiz built from the same global CO2 dataset"
order: 2
header:
  teaser: https://miro.medium.com/v2/resize:fit:1400/1*l9s0ITb6UVlaDuBcDk_lYw.png
  overlay_image: https://miro.medium.com/v2/resize:fit:1400/1*l9s0ITb6UVlaDuBcDk_lYw.png
  overlay_filter: 0.6
---

**Team:** Shannon Hendrick, Jess Carr, Justin Caudle · **Modality:** Interactive data visualization

**Try it:** [Analytical dashboard](https://jesse-carr.github.io/hci/) · [Persuasive visualization](https://shhendrick24.github.io/DS--2-Viz/) · [Demo video](https://drive.google.com/file/d/18HbK-NyIFkoWw1_N4G9z7vl26Lm3O15W/view?usp=sharing)

Carbon dioxide emission is an important driver of global climate change. There are many publicly available sources of carbon dioxide emissions data, but there are challenges associated with understanding and comparing a country’s carbon dioxide emissions to world totals. Other large data sources provide relevant information, but presenting information in purely numeric form is not the best approach for sharing insights about trends in the data.

Our team explored methods for presenting information about carbon dioxide emissions worldwide. We created two interactive designs using the same data, one information tool and one persuasion tool, to communicate information about carbon dioxide emissions worldwide. The analytical visualization was designed to help users explore and compare data for different countries and identify other patterns. The persuasive visualization was designed to help users remember emissions data and reflect on the impact of human activity on the environment. This project allows us to learn how visual design factors, including color, size, arrangement, and interaction, affect human processing of information.

## Our Data Source

Our group chose a dataset from CORGIS that provided data on global carbon dioxide emissions from 1992 to 2018. We selected this dataset because we felt that our classmates would feel connected to the growing problem of global warming. We reasoned that having this familiarity with the topic would make them more inclined to interact with our visualizations. To see a more in-depth description of our dataset: [Global Emissions Data](https://corgis-edu.github.io/corgis/csv/global_emissions/).

The data included key attributes such as global share of CO2 emissions, CO2 production totals, and also broke down CO2 emissions by industry like coal or oil. Additionally, the dataset provided valuable information about the countries in the set, offering population and GDP. The data was aggregated by country and sorted into descending year order, which allowed us to easily sort through the countries.

## Ideation for Analysis Visualization

### Design Sheet #1: Ideation

![1st design sheet](https://miro.medium.com/v2/resize:fit:1400/1*qLQ95AggelTy9CboGSFeZA.png)
*1st design sheet, curated by all three members.*

**Description:** This sheet served as our initial group brainstorming session to gather our thoughts and map our ideas. We began by briefly describing the dataset and naming any key attributes we wanted to focus on. Then, we moved into actual sketches of different visualizations. We bounced different ideas off of each other and sketched out the ones we liked best. Since our data spanned the entire globe, we thought it was important to include various maps showing the distribution of emissions. This was the time to be creative and say any ideas that came to mind to figure out the best ways to show carbon emissions. We then categorized, refined, and combined our ideas into three main visualizations that would guide our project.

**Key Points:**

- **Map Visualizations:** Choropleth map of the globe that could be then broken down by country to show overall carbon emissions, overview of distribution using a bubble map
- **Bar chart + Smoke plot:** More creative to make the visualization fun for viewers, combine stacked bar chart with factory visual showing more breakdown of emissions by country
- **Timeline Trends:** Important to have year sliders to show how emissions have changed over the 25 year stretch

### Design Sheet #2: World to Country View

![2nd design sheet](https://miro.medium.com/v2/resize:fit:1400/1*3l1rq3Qe9Z1g6XmHZH3wtg.jpeg)
*2nd design sheet, curated by Jess.*

**Task:** Explore the amount of CO2 emissions countries emit between 1992–2018.

**Description:** This visualization is a choropleth world map that displays the total amount of emissions a country produces in a given year using color. The opacity of the color in a specific country is determined by its total compared to other countries. The more emissions a country produces the darker their color is. This will allow the user to see which countries are heavily contributing to global warming with their production and which countries are changing course and are limiting their emissions. When the user first sees the globe, they can move the globe around and select a country they’re interested in (if a country’s data isn’t available then the user will not be able to select it & there won’t be any color on it). Upon selection, the visualization will zoom into the specified country and the user can use the Year slider to move between 1992–2018 with the color on the country responding accordingly.

**Discussion:** This visualization is a great way for a user to get entry-level knowledge about global emissions. Having the world map containing all the countries gives a “fun” adventure for the user as there’s lots of variety. At the same time, this could be overwhelming for the user and could prove difficult if they aren’t well-versed in geography.

### Design Sheet #3: Global Overview

![3rd design sheet](https://miro.medium.com/v2/resize:fit:1400/1*6bB3kCRm7lcZnwbSvVgIMA.png)
*3rd design sheet, curated by Shannon.*

**Task:** Provide an overview of the amount of CO2 emissions to visualize the scale.

**Description:** This is a bubble map of the world showing the distribution of carbon emissions across the globe. The larger the bubble, the higher the CO2 emissions in that country. This visualization also has a hover feature that pulls up the specified country’s population, GDP, and emission percentage. Similar to our second design sheet, this allows users to see where clusters of high emissions lie throughout the world. It exemplifies which countries contribute most significantly to global warming. By providing the hover box with information on the country, users can begin to make possible connections between things like population and CO2 emission share.

**Discussion:** While this map is visually appealing, it is also quite similar to our second design sheet idea. This version provides valuable information and gives users a sense of the scale of this issue. It also does not overwhelm users with information and is simple to navigate. However, after taking all discussion and feedback into account, we ultimately pivoted away from this visual as we found it repetitive.

### Design Sheet #4: Stacked Area Chart

![4th design sheet](https://miro.medium.com/v2/resize:fit:1400/1*Yb-2vZmpwmz-Ax3N4oyvyA.png)
*4th design sheet, curated by Justin.*

**Task:** Compare CO2 emissions data for countries from 1992 to 2018 and provide data on individual countries’ proportions of global CO2 emissions.

**Description:** This visualization is a stacked area chart that displays CO2 emissions by country over time. The x-axis represents years from 1992 to 2018, and the y-axis represents total CO2 emissions. Colors are used to represent different countries’ CO2 emissions. The size of each colored area corresponds to the amount of CO2 emissions for that country. These colored areas are stacked to show CO2 emissions for multiple countries on the same chart. Other features of this visualization include information about changes in CO2 emissions over time and which countries contribute the most CO2 emissions. Interactive features of this visualization include the ability to hover over countries’ colored areas to learn more about their CO2 emissions in a particular year and to click countries off and on in the chart legend to better view information about selected countries. The main goal in creating this visualization was to communicate that a few countries account for most of the world’s CO2 emissions and that CO2 emissions are increasing globally.

**Discussion:** This visualization appears to be an effective way to display information about CO2 emissions by country because it allows viewers to compare a country’s emissions with global trends in a single image. Color coding and other techniques are used to differentiate information about different countries in the visualization, and a stacked area graph is used to show how the emissions of multiple countries combine over time. Benefits of this visualization include making it easier for users to grasp the scale of CO2 emissions without numbers. Drawbacks of this visualization include usability issues that may arise with a large number of countries displayed. Another drawback is that it can be difficult for users to compare data from the middle of a stacked area graph because there is no common baseline for comparison. Steps to improve this visualization could include reducing the number of countries displayed at one time and offering users the option to select countries for comparison. These steps can improve usability while retaining important information about global CO2 emissions.

### Design Sheet #5: Final Realization

![5th design sheet, page 1](https://miro.medium.com/v2/resize:fit:1400/1*vmOeTZZAxndnhpi-NGrrlw.jpeg)

![5th design sheet, page 2](https://miro.medium.com/v2/resize:fit:1400/1*HQ3x3bJuMkmktLC58ABohQ.jpeg)
*5th design sheet, curated by Jess.*

Our final design sheet drew on elements from previous design sheets. The visualization will be a dashboard that consists of the world choropleth map (this is what the user will first see on our visualization), a stacked bar chart that displays a selected country’s CO2 emission breakdown from 1992–2018. The user’s selection of a country on the world map will “lock” the stacked bar chart to that specific country and clicking on the country again “unlocks” that specific vis. Lastly, there is a stacked area chart that displays the top 5 countries’ global share of emissions from 1992–2018. Each country’s area will be determined by a different color. There are also tooltips activated when hovering over the bars in the stacked bar chart and the area of a specific country in the stacked area chart. These will provide the user further information and clarity on the dataset. This visualization provides not only a strong overview of emissions in the world but also gives you the opportunity to delve deeper and find more insights.

## Final Analysis Visualization

![World choropleth map](https://miro.medium.com/v2/resize:fit:1400/1*l9s0ITb6UVlaDuBcDk_lYw.png)
*World choropleth map detailing emissions by country.*

![Stacked bar chart](https://miro.medium.com/v2/resize:fit:1400/1*Fe_iFYzN-8kjvxeQVg_CLg.png)
*Stacked bar chart breaking down a selected country’s CO2 emission types.*

![Stacked area chart](https://miro.medium.com/v2/resize:fit:1400/1*r8LiUsraWOcBgp8rH6d5qg.png)
*Stacked area chart highlighting the global share of emissions by the top 5 emitting countries from 1992–2018.*

For the final visualization dashboard, [linked here](https://jesse-carr.github.io/hci/), we focused on providing a detailed overview of emissions production across countries using the world choropleth map, while also highlighting specifics within a country (when selected) using a stacked bar chart showcasing a country’s CO2 emission breakdown. The stacked area chart provides another layer of detail for the user as it highlights the global share of emissions amongst the top 5. Our visualization aligns with our design goals with the only additions being an increase of interactivity for the user. Functions like selecting a country on the choropleth map, clicking on the play animation which shows a visual transition of the increase/decrease of CO2 emissions across countries over time, filtering out specific CO2 emissions or countries in the stacked bar chart and the stacked area chart, respectively, and the tooltip upon hover across all three visualizations give the user a number of ways to explore and analyze the data.

We had an opportunity to further strengthen our visualizations after class presentations and we tackled the following:

- **Stacked Area Chart.** For our Top 10 Emitters Breakdown visualization, we had the x-axis as the 10 countries rather than time. Dr. Williams advised us that time is the conventional measurement for a stacked area chart and we should follow suit. Now our current area chart adheres to the time convention and for each country’s color representation it is broken up into similar hues to signify the CO2 breakdown on the chart. We also decided to cut the number of countries from ten to five as it would be cleaner to look at.
- **Floating Year on Choropleth Map.** In the Geography visualization, when you clicked on the play sequence the years would be displayed as floats. So if you stopped the simulation at a specific point you’d see the year be displayed as “2003.7.” Since this isn’t the way we read time, we fixed it up by keeping the float calculation in the backend as it allowed for cleaner simulation runtime but for the years to be displayed as integers on the visualization page.
- **Adding indicators to the filter features.** In both the Time Series and Top 5 Emitters Breakdown visualizations, we gave the user the ability to click on specific parts of the legend to filter in and out specific emissions and countries. The issue was that there wasn’t a clear indicator on our page that told the user that they can do that, we only knew since we created the visualization. So for both visualizations, we added check boxes next to each emission type and country to provide clearer understanding for the user. We also included a note at the bottom of the Top 5 Emitters Breakdown that states “*Legend Tip: Click any legend item to toggle/hide it, or double-click to isolate that specific series.*”
- **Severity Score Calculation.** The Geography visualization calculates a severity score for each country to determine how much color they are going to receive for their emissions total. We previously did the raw score (adding the country’s CO2 total + N2O + CH4 columns) and were made aware that it makes it harder to see the differences in severity as countries like China and the US are so much worse in severity than other countries. So we decided to do a logarithmic calculation that properly accounts for this and allows for a better ability to make observations on the choropleth map.

## Ideation for Persuasive Visualization

### Design Sheet #1: Ideation

![1st persuasive design sheet](https://miro.medium.com/v2/resize:fit:1400/1*G3dDXkMTa1DkbUs-soW_ew.png)
*1st design sheet, curated by all three members.*

**Description:** Our first design sheet for the persuasive visualizations went similarly to our first design sheet for the analytical visualizations. We began again by describing the dataset and laying out the key attributes. After the initial brainstorming, we began sketching the ideas on our paper. We struggled with the persuasive aspect of this visualization and underwent multiple iterations of ideas and designs. The first idea was another map of the world using a heat map to vary the visualization technique. The next ideas focused more on the country to country variation. The second visualization included different sectors of carbon emissions such as gas, oil, coal, and flaring. We also experimented with line graphs and stacked area charts to show trends over time.

**Key points:**

- **User Interaction:** Allow users to click on the map to see the line graph so they are not just idle viewers
- **Trends + Proportions:** Show how carbon emissions ebb and flow over time, provide the breakdown of what goes into the total carbon emissions

### Design Sheet #2: Kinds of Emissions

![2nd persuasive design sheet](https://miro.medium.com/v2/resize:fit:1400/1*QlJOsb75A6mWagbV_C17Xg.jpeg)
*2nd design sheet, curated by Jess.*

**Task:** Compare the different kinds of emissions a specific country was producing between 1992–2018.

**Description:** This visualization is a stacked bar chart that displays the various CO2 emissions a specific country was producing between 1992–2018. The x-axis represents the year and the y-axis represents the emissions total in kilotons. For every different emission type that the country produces in a given year, it will be represented in a different color. In the sketch, shading was used as the differentiator between types as a pencil was the writing utensil but that would be reflected in the final visualization. Coal was fully shaded, Gas was diagonal lines to the right, Oil was blank, & Flaring was diagonal lines to the left and right. There are other emission types but the sketch uses four as an example. This allows the user to break down a country’s emissions to a more granular scale in order for the user to see the full emission allocation. The story we’re trying to tell is what’s really driving a country’s high emissions or which sector has promoted a great decrease. The user will be able to move through the years by pressing on the left & right arrows to change the years displayed. So pressing on the right arrow will display 1998–2003 and it will continue until 2018. The user will also be able to change their country by clicking on the dropdown arrow next to the current country. They have the option of either scrolling or typing to find their next desired country.

**Discussion:** This visualization is a great way to show the various emission types to a user as more granularity in our visualizations provides for more areas of analysis by the users. The arrows for the years probably aren’t a great idea as it would be quite inconvenient to flip back and forth between visualizations when you want to compare years that are more than 6 apart. Some areas of change could be scrolling or simply having all the years visible at once.

### Design Sheet #3: Smoke Plot

![3rd persuasive design sheet](https://miro.medium.com/v2/resize:fit:1400/1*qzkyBkHLNeQsfKWSmmsU3g.png)
*3rd design sheet, curated by Justin.*

**Task:** Compare the CO2 emissions produced by different countries between 1992–2018 while showing the different sources contributing to each country’s total emissions.

**Description:** This visualization combines a horizontal bar chart with images of smoke coming from industrial buildings. Each country would have its own industrial structure, and the amount of smoke coming from the building would represent the total CO2 emissions produced by that country. The longer the smoke extends, the more CO2 that country produces. The x-axis represents CO2 emissions in billion metric tons, while the y-axis lists the different countries being compared. The smoke would also be divided into different colors to represent emission sources such as coal, oil, natural gas, cement, and flaring. This would allow users to compare not only the total emissions between countries but also the different sources contributing to those emissions. Users would be able to hover over a country’s smoke to see its exact emission values and use a year slider to change the data displayed between 1992 and 2018. The main goal of this visualization is to make the differences in CO2 emissions easier to recognize by connecting numerical information to a familiar image of industrial pollution. By using smoke instead of traditional bars, the goal was to create a more persuasive visualization that would encourage users to think about the environmental impact of industrial activity.

**Discussion:** This visualization is an interesting way to display CO2 emissions because it combines the accuracy of a traditional bar chart with a more visually engaging representation of industrial pollution. The smoke allows users to quickly recognize which countries produce more emissions, while the different colors provide additional information about emission sources. One concern with this design is that the smoke could make it difficult to compare exact values, especially when countries have similar emissions. Another limitation is that CO2 is invisible so the smoke is only a visual in the representation rather than an accurate visual of what CO2 is. Some improvements will be to include more labels so users could have a better understanding and learning experience.

### Design Sheet #4: Top 5 Contenders

![4th persuasive design sheet](https://miro.medium.com/v2/resize:fit:1400/1*_PEzwiRYDUmac7UnWyFrYw.png)
*4th design sheet, curated by Shannon.*

**Task:** Show the world’s top 5 CO2 emissions leaders and compare it to the rest of the world.

**Description:** This visualization was a simple pie chart pulling the world top 5 emitters and showing their global shares of CO2 emissions in comparison to the rest of the world. The goal here was to show users that this is a relatively isolated problem. The top 5 countries account for over half (57.8%) of global CO2 emissions. Additionally, this visualization would offer a hover feature showing the named countries’ populations, GDPs, and global share of emissions. We chose to focus specifically on the year 2018 as it was the most recent year of data available to us.

**Discussion:** This is a simple but effective way to communicate the scope of the problem. This sketch became the origin of our final persuasive visualization. After group discussion and feedback, we chose to disregard the pie chart, but keep the importance of the top 5 emitters. We found the story behind this interesting for viewers to follow. Providing viewers with the top 5 countries forces them to recognize that those countries are responsible for over half of the world’s emissions.

### Design Sheet #5: Final Realizations

![5th persuasive design sheet](https://miro.medium.com/v2/resize:fit:1400/1*rwNtuyvm6p534PUXBU3Bvw.png)
*5th design sheet, curated by Shannon.*

Our final design sheet was based heavily on feedback received based on our initial sketches. The group’s initial thoughts and design sheets evolved into what is seen on the final design sheet. We received clarification surrounding the meaning of persuasion in this visualization which led us to take more of a fun approach. The initial designs fell more under the analytical section, and felt repetitive compared to our previous work. We pivoted in order to tell more of a story with our visualizations and make them more exciting for viewers to interact with.

The first visualization is the start of the game where viewers are asked which countries they think are the top 5 emitters. After selecting the countries, viewers move to the second page, where they estimate what percentage of the global share those countries represent. After they make the guess they press reveal which provides the answer to the top 5 and percentage. The next visualization is a bar chart that shows the top 5 countries’ global share of CO2 emissions. We chose to have factories with smoke coming out as the “bar”. The final visualization is a scatterplot of the top 20 CO2 emitters, comparing each country’s total CO2 emissions with its per capita emissions.

## Final Persuasive Visualization

![Quiz start](https://miro.medium.com/v2/resize:fit:1400/1*MyTrOuClK1JfqUfMte6K4w.png)

![Quiz of top 5 CO2 emitters](https://miro.medium.com/v2/resize:fit:1400/1*DDnBCAKwEia4rPjSv9zhKQ.png)
*1st page of the visualization: the user takes a quiz on the top 5 CO2 emitters.*

![Percentage guess](https://miro.medium.com/v2/resize:fit:998/1*S2AgOXH0KyKSTPFLTLILIA.png)

![Quiz results](https://miro.medium.com/v2/resize:fit:1004/1*itq6gxmhpSeBcye6aA4ZYQ.png)
*2nd page of the visualization: the second part of the quiz and results.*

![Smoke towers](https://miro.medium.com/v2/resize:fit:1126/1*yvEhOWvI9aSRQtySkUScJg.png)

![Smoke towers and scatterplot](https://miro.medium.com/v2/resize:fit:876/1*BIf5GJRXFI4mwnmrvbLBnw.png)
*3rd page of the visualization: smoke towers (with smoke effect) and scatterplot.*

Our final visualization, [linked here](https://shhendrick24.github.io/DS--2-Viz/), was designed to encourage users to think critically about worldwide carbon dioxide emissions through an interactive experience. The visualization prompts users to guess the five largest CO2 emitting countries. Then, the visualization prompts users to estimate the share of global CO2 emissions those five countries contribute. Actual values are displayed to users for comparison with estimates. We used this approach to encourage users to interact with the data visualization. Asking users to make predictions helped them uncover misconceptions about global carbon emissions. An advantage of our visualization tool is that it can show total and per capita emissions for each country. This provides users with other perspectives on cross country differences in emissions. Overall, our goal was for participants to remember more about international emissions and to consider international variations in emissions.

**Changes from FDS to Implementation:** We had sketched a reveal button after the percentage question, but initially it would reveal the other visualizations. This left participants wondering if they had the answers correct. We added a results page, shown above, that gives users a score based on how well they performed in the game. Each game is scored out of 100, with 50 points for correctly picking the top five emitters at 10 points each and 50 points for how close the player’s guess is to the real combined share of 57.6%. We also added a year slider to the scatterplot so viewers could see how the trends change over time. Lastly, we added an explicit percentage to the smoke plot so viewers did not have to guess.

**Changes from Feedback:** After presenting our initial version of the visualization to our class, we received some points of feedback to change for our final version. First, the scatterplot was in a log scale and had extra lines added within it, which made it confusing for users to understand the axes. We removed the log scale and cleaned up the plot to make it easy to read. To help players see which way to slide, we added 0% and 100% labels to the ends of the guess slider, which originally showed only its 50% starting point. We added a search option and country flags to the first page of the visualization so users could quickly find the country they were looking for. During a presentation the smoke animation failed to appear on a computer set to reduce motion, so we added a Play and Pause smoke button beside the view toggles and made the paused smoke display at each country’s full height so the chart still reads clearly.

## Demo Video and Reflection

[Watch the demo video](https://drive.google.com/file/d/18HbK-NyIFkoWw1_N4G9z7vl26Lm3O15W/view?usp=sharing){: .btn .btn--info}

The analytical and persuasive visualizations are both powerful in their own ways. In our analytical vis, the information is immediately “given” to you in a sense. You immediately see a map lit up in different shades of red and you’re thinking “I have to do something.” Many analytical visualizations have this preconceived notion that the user has some sort of prior knowledge of the dataset or field that the visualization is centered on. Therefore, they tend to build their visualization around that. We feel as though our visualization is more “inviting” on that front, with our additions of user functions, instructions, and legends, but you do feel some of those limitations of exploring deeper because of the learning curve. That’s the beauty of the persuasive visualization because despite it utilizing the exact same dataset, the story it undergoes to capture the user’s attention is drastically different from the analytical. Starting off with a simple fun quiz about the 5 biggest CO2 emitters allows the user to ease into the content of the visualization regardless of their prior knowledge. So when they see their score and click on “Click to see more” to get into the heart of the vis, they have already gotten some insight from the quiz and can continue to build on that. The smoke tower vis with the smoke effect and the scatterplot nicely complement this growth as well. This doesn’t make a persuasive vis miles better than an analytical one, it’s more about who your audience is and deciding what kind of visualization will benefit them. Undergoing this challenge as a group was incredibly fun and it was cool to have an opportunity to dive into the world of data visualization.

---

[Read the original article on Medium →](https://medium.com/@jecarr/visualizing-carbon-emissions-across-the-world-df899625c376){: .btn .btn--primary .btn--large}
