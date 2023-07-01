ECSS Environmental Citizen Sensor Station Prototype 

by https://fiff.de/ and https://tdrm.eu/

In 2022 this development was funded by https://www.deutsche-stiftung-engagement-und-ehrenamt.de/

The station consists of the main-board in a closed case, including a LoRaWAN module https://en.wikipedia.org/wiki/LoRa#LoRaWAN, and a sensor-board in an "external" case with some holes. We constructed a V3 first version and a V4 second version of the mainboard and the sensorboard. We produced five V3 and ten V4 samples to test them and to continue with the development of the microcontroler- and the server-software.

We use a MC STM32G071CBU3 https://www.st.com/en/microcontrollers-microprocessors/stm32g071cb.html and develop the firmware with STM32CubeIDE https://www.st.com/en/development-tools/stm32cubeide.html. Now we plan to completely rewrite the mc-firmware, considering to use https://en.wikipedia.org/wiki/ThreadX without ms azure link.

In the next hardware revision (pcb) we want to integrate everything into a single case, integrate up to four dc/dc-converters straight onto the pcb without using modules, use one battery cell instead of two, use a larger mc and put more environmental sensors onto the pcb, beside a lot of small changes.

Someday we would like to integrate a https://de.wikipedia.org/wiki/Automatic_Dependent_Surveillance receiver, using a cheap DVB-T tuner with analog output, and correlate flight tracks with the noise level from the sky. But this will be a story for itself.

Here are some impressions

![ECSS-V3-PV](https://github.com/PeterKamm/Environmental-Citizen-Sensor-Station-FIfF-DSEE/assets/88279758/3e310dea-1c1b-48bb-9726-22504a1688c9)

![ECSS-V3](https://github.com/PeterKamm/Environmental-Citizen-Sensor-Station-FIfF-DSEE/assets/88279758/e5644914-241f-4c09-b6c4-2bf54d068a89)

![ECSS-ext-V3](https://github.com/PeterKamm/Environmental-Citizen-Sensor-Station-FIfF-DSEE/assets/88279758/d729bd80-5036-4e13-851b-04e10970dbfb)

![ECSS-V4-top](https://github.com/PeterKamm/Environmental-Citizen-Sensor-Station-FIfF-DSEE/assets/88279758/763707d1-135e-4753-be3f-8f535e78ab91)

![ECSS-V4-bottom](https://github.com/PeterKamm/Environmental-Citizen-Sensor-Station-FIfF-DSEE/assets/88279758/403961cb-1782-4977-bd30-893bc9783fb5)



![DSEE-logo-k](https://github.com/PeterKamm/Environmental-Citizen-Sensor-Station-FIfF-DSEE/assets/88279758/b9b0feb6-8866-45d5-b068-3293abdbffe4)


Gefördert von Deutsche Stiftung für Engagement und Ehrenamt

Funded by German Foundation for Engagement and Volunteering



