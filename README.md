# SafeStep · Prioritizing manhole inspections

Where should a city send inspection crews first when it lacks a complete map of manholes? Our team combined estimates from street imagery with indicators of cracking and overflow to highlight the **top 10% of areas by risk score**.

**Second Prize** · 2025 Climate Change Response Business Idea Competition

## Explore the project

- [Interactive map](%EC%83%81%EC%9C%84%2010%25%20%EB%A7%A8%ED%99%80%20%EC%9C%84%ED%97%98%20%EC%A7%80%EB%8F%84.html). Download the HTML file and open it in a browser with an internet connection to load the map tiles.
- [Presentation in Korean](2025%EA%B8%B0%ED%9B%84%EB%B3%80%ED%99%94%EB%8C%80%EC%9D%91%EA%B3%B5%EB%AA%A8%EC%A0%84_PPT_SafeStep.pdf)
- [Project proposal in Korean](2%EC%B0%A8_2025_%EA%B8%B0%ED%9B%84%EB%B3%80%ED%99%94%EB%8C%80%EC%9D%91_%EB%B9%84%EC%A6%88%EB%8B%88%EC%8A%A4_%EC%95%84%EC%9D%B4%EB%94%94%EC%96%B4_%EA%B3%B5%EB%AA%A8%EC%A0%84_%EA%B8%B0%ED%9A%8D%EC%95%88_Safestep.pdf)

## From road images to inspection priorities

1. **Estimate manhole distribution.** I cleaned and labeled road images, detected manholes with YOLO, and used observed spacing and density to estimate their distribution across a road network built with OSMnx.
2. **Assess risk.** I developed a crack-risk index using vibration, manhole spacing and the share of vulnerable pedestrians. I combined it with the team's overflow analysis to map inspection priorities.
3. **Check the estimates.** I compared estimated counts with administrative totals. This check evaluates aggregate counts and cannot establish the accuracy of individual locations.

The map guides field inspections. A high score indicates a priority for inspection, not a confirmed defect. This repository contains the map and competition materials. The analysis code is not included.
