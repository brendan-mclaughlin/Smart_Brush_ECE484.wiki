# ECE484 Group Project 
Group Members: 
- Brendan McLaughlin
- Jack Del Vecchio

## Details
- We intend to use a raspberry pi pico w to take the sensor data, process it, and display the statistics to a webpage.
- A few sensors will be required to ensure that when the toothbrush is on someone is actually brushing their teeth. There a some cheap options for accelerometers and tilt sensors that would could combine together to sense brushing.
- We are going to design a 3D printed case to hold the sensors, pico w, and battery that will slide onto an existing toothbrush.

## Timeline
- I already have a pico running a simple http server controlling the onboard LED.
- We need to pick out the specific sensors and order them.
- We need to wire up the circuit to read all of the data from the sensor/s.
- Once the circuit is designed we can start building the case that will attach it to the toothbrush.
- Once we have the circuit built and on the toothbrush we can focus more on the gamification of the device.


## Proposal 
- For our project we want to create an IoT smart tooth brush that will accomplish the following:
 1. Use different sensors to gamify the act of brushing your teeth. We will gamify this task by using different motions sensors such as tilt sensors, gyroscopes, and/or accelerometers.
 2. Record and display these metrics by connecting our tooth brush device the internet/smartphone.

- By adding these features to a toothbrush, children will be more inclines to brush their teeth and will allow parents to track their kids' brushing habits.


## Pico MicroPython Code Examples
 - Getting date and time of Pico. The only concept of time that the Pico has is the time since boot. We must use an online API to get date and time of our specified region. We will be pinging [this website](http://worldtimeapi.org/) in order to get date and time.
- Code goes as the following:
***
    import ssl
    import socketpool 
    import adafruit_requests

    url = "http://worldtimeapi.org/api/timezone/America/Chicago"
    pool = socketpool.SocketPool(wifi.radio)
    requests = adafruit_requests.Session(pool, ssl.create_default_context())
    response = requests.get(url)
    response_as_json = response.json()
    print(response_as_json)
    print()
    print(response_as_json['datetime'])
    print(response_as_json['day_of_week'])
***

## Results 
[![Final Demo](https://i3.ytimg.com/vi/YmngeI_SliU/maxresdefault.jpg)](https://www.youtube.com/watch?v=YmngeI_SliU)
![](https://github.com/brendan-mclaughlin/Smart_Brush_ECE484/blob/main/mobile_photo_cropped.jpg)
![Circuit Diagram](https://github.com/brendan-mclaughlin/Smart_Brush_ECE484/blob/main/picoDiagramLabeled.jpg)


### Components 
- Raspberry Pi Pico W [Link](https://www.amazon.com/Raspberry-Pre-Soldered-Microcontroller-Development-Dual-Core/dp/B08X7HN2VG/ref=asc_df_B08X7HN2VG/?tag=hyprod-20&linkCode=df0&hvadid=524643816709&hvpos=&hvnetw=g&hvrand=3933395681973497729&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9015640&hvtargid=pla-1243606057325&psc=1)
- LIS3DH Accelerometer [Link](https://www.digikey.com/en/products/detail/adafruit-industries-llc/2809/5774319?utm_adgroup=Evaluation%20Boards%20-%20Expansion%20Boards%2C%20Daughter%20Cards&utm_source=google&utm_medium=cpc&utm_campaign=Shopping_Product_Development%20Boards%2C%20Kits%2C%20Programmers&utm_term=&utm_content=Evaluation%20Boards%20-%20Expansion%20Boards%2C%20Daughter%20Cards&gclid=Cj0KCQjwu-KiBhCsARIsAPztUF1T8Q1AwmplHQ4H2rhk8RZokdOwzzO-hYO0pBMO4_GIGy4N9QP63dgaAk5mEALw_wcB)
- 3.7 Lithium Ion Polymer Battery 420mAh [Link](https://www.amazon.com/EEMB-1100mAh-Battery-Rechargeable-Connector/dp/B08FD39Y5R/ref=asc_df_B08FD39Y5R/?tag=hyprod-20&linkCode=df0&hvadid=507735921252&hvpos=&hvnetw=g&hvrand=18124578881141989132&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9015640&hvtargid=pla-1013606631553&th=1)
- Mini Vibration Motors [Link](https://www.amazon.com/DIANN-Vibration-Button-Type-10mmx2-7mm-Appliances/dp/B0B4SK8M1C/ref=asc_df_B0B4SK8M1C/?tag=hyprod-20&linkCode=df0&hvadid=632166188309&hvpos=&hvnetw=g&hvrand=8182558457654350365&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9015640&hvtargid=pla-1944553480483&th=1)

### Future Work/Issues
- We were unable to get a 3D printed toothbrush case enclosing our electronics. As we got closer to our demo day we had to make the decision to focus our time on fully implementing all of our ideas to our imbedded system rather than putting our time towards 3D modeling and printing. From both of our experiences within our Capstone projects, we have run into a lot of uncontrollable printing issues.
- With our current design, we have the webserver being hosted on the Pico itself. With this design the website is only available when the Pico is turned on. We had the idea of having the web server being hosted on a different Raspberry Pi and have it acting as a hub. Whenever we would turn on our toothbrush, it would ping our website with the newest data, also allowing the user to see the website when the toothbrush is off. Another inspiration behind this idea came from our WIFI troubles with the Pico. Due to Miami's network security, we are unable to connect Raspberry Pi Picos to the network. In order to counter this, we use a Raspberry Pi that could be accepted on the network(ex. Pi 2, 3, 4). 
- Due to the newness of Raspberry Pi Pico W, we were unable to find working packages allowing us to set certain pins to low power mode. We also thinking that due to it being so new, we were unable to connect to iPhone hotspots.


