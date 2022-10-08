When first launching the app, you need to configure your desired controls via a json file.

### A minimal Config would look like this:

![Minimal_comments](https://user-images.githubusercontent.com/29007078/194730587-19ff2c82-1623-4a3e-a45f-96ba6a5da591.png)

this config would result in this Entry in the Device Controls menu:

![Screenshot_20221009-005827](https://user-images.githubusercontent.com/29007078/194730695-0474aaa8-5acb-46f5-860f-893c36e73cfe.png)


When tapping on it it will connect to the specified MQTT Server, send the onCommand to the Server and change the visual appearance of the button:
![Screenshot_20221009-005835](https://user-images.githubusercontent.com/29007078/194730759-2b2d4c6a-4b98-4e4c-accf-e72076c2e28a.png)

### We could now add another Control:
This time we choose to model a Washing Machine (A overview of supported visuals can be found [here](https://github.com/Cast39/MQTT_Device_Controls/wiki/Device-Type-Customization)). The resulting Config would look like this:
![Example2_comments](https://user-images.githubusercontent.com/29007078/194730998-967d68cb-4fc0-4f94-8eec-f2df72234d26.png)

### And the Device Control Menu would look like this:


![grafik](https://user-images.githubusercontent.com/29007078/194731064-8d62c55e-3205-45e3-884d-3ab637731d39.png)

For further info have a look [here](https://github.com/Cast39/MQTT_Device_Controls/wiki/Config-file-creation)
