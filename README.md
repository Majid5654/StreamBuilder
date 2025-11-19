# Lab 6: StreamBuilder

## Question 12

- Explain the meaning of the code in steps 3 and 7!

Step 3 defines how the stream produces data. Inside the getNumbers() method, the code uses yield\* Stream.periodic(...), which means it creates a stream that automatically runs at a fixed interval — in this case, every 1 second. Each time the interval triggers, a Random() object generates a random integer between 0 and 9 using random.nextInt(10). That number is then returned and becomes the next value emitted by the stream. Because this happens continuously, the stream keeps sending a new random number every second without stopping.

Step 7 is responsible for listening to the stream and updating the UI every time a new number arrives. The StreamBuilder subscribes to the numberStream, and every time the stream emits a value, Flutter rebuilds the widget inside the builder function. If the snapshot contains data (snapshot.hasData), it shows the current number on the screen in a large font size. If there is an error, it prints “Error!”, and if there is no data at all, it returns an empty widget. This step ensures that every new random number from Step 3 is immediately displayed in the app interface.

- Capture your practical results in GIF format and attach them to the README..

  ![result](IMG/1.gif)
