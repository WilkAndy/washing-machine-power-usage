# Bosch washing machine energy usage

## Washing machine

- 9kg capacity
- 1400rpm spin speed
- Serie 8
- E-Nr: WAW28420AU/24

These are not randomised tests.  Most pertinently:, I tend to choose "cotton" for loads that are mostly cotton, and they may be bigger loads or more energy-intensive to spin.  The "eco" vs "speed" is pretty random, however, as I usually choose one of these depending on the time I have available, and the choice is much less dependent on what or how much I'm washing.

## Results

![Box and whisker](plot_data.png)

## Conclusions

- Energy usage clearly depends on temperature.  A useful rule of thumb is energy usage is $0.02\times(T - 20)$ kWh.  Viz, very small for cold washes, 0.2kWh for 30degC, 0.4kWh for 40degC, and 0.8kWh for 60degC.  Probably, the cold-water temperature is about 20degC here in Australia.  Heating water is the dominant energy requirement.
- Within one cycle type and temperature, there is substantial variation.  Anecdotally, I suspect the variation depends on type and amount of clothes to be washed.  In practice, it's difficult to check this because I don't wear exactly the same clothes all the time!
- Mix speed at 40degC has a statistically higher energy usage than Mix eco at 40degC.
  - Mix speed: mean = 0.398 kWh, SD = 0.081, n = 47
  - Mix eco:   mean = 0.323 kWh, SD = 0.063, n = 30
  - Difference in means (speed - eco) = 0.075 kWh
  - 95% CI for difference = [0.042, 0.108] kWh
  - Welch t-test: t = 4.537, df = 72.3, p = 2.219e-05


