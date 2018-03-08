1. Use a string indicator to show the localized current date and/or time.

![image](https://user-images.githubusercontent.com/19363262/37148206-dcad4050-22c9-11e8-9f7b-17b7d366c1fe.png)

2. Use a key in the phrase dictionary to store the localized [date or time format strings](http://zone.ni.com/reference/en-XX/help/371361H-01/glang/codes_for_time_format_str/). 

![image](https://user-images.githubusercontent.com/19363262/37148235-f4d25d32-22c9-11e8-9982-2b29c523b393.png)

3. Use Get Localized Phrase to obtain the format string for the current language and pass that into Format Into String with Get Date/Time In Seconds to get the localized date or time string. 

![image](https://user-images.githubusercontent.com/19363262/37148609-5af3d9fa-22cb-11e8-8130-e0e4f925bc00.png)

