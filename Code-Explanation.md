![Screenshot 2024-05-17 150945](https://github.com/CarloB26/GuessingGame/assets/153125389/8af83b75-9e09-4270-8d5c-85b406896213)

At the top of the code the variables are declared, where there is the button and LED array, with the pins assigned to each of the buttons and LEDs, it also declares a random number which is the randomizer for the button combination. 

![Screenshot 2024-05-17 151706](https://github.com/CarloB26/GuessingGame/assets/153125389/99d85a59-16eb-4062-b4a0-4240f36788a9)

for (int i = 0; i < 5; ++i) { pinMode(button[i], OUTPUT);: This for loop iterates over each element of the button array. For each element, it sets the pin mode to OUTPUT using the pinMode() function.

![Screenshot 2024-05-17 152310](https://github.com/CarloB26/GuessingGame/assets/153125389/31936713-00c7-4bc6-b5a7-0e50873dce49)

for (int i = 0; i < 5; ++i) : This for loop iterates over each element of the led array, it starts with i equal to 0 and increments i by 1 in each iteration until i is no longer less than 5.

digitalWrite(led[i], HIGH);: Inside the loop, this line sets the digital output pin specified by led[i] to HIGH state, it turns on the LED connected to the pin represented by led[i].

digitalWrite(led[i], LOW);: Inside the loop, this line sets the digital output pin specified by led[i] to LOW state. It turns off the LED connected to the pin represented by led[i]. 

![Screenshot 2024-05-17 152506](https://github.com/CarloB26/GuessingGame/assets/153125389/88c6af59-d86d-4f99-a69d-35bccdc8076e)

if(digitalRead(button[i]) & (randNum >> i) & 1) {: This line contains a conditional statement, it reads the state of the button connected to pin button[i], if the bitwise AND operation between the state of the button, a shifted value of randNum, and 1 evaluates to true (non-zero), the condition is true.

currNumber |= 1 << i;: This line updates the currNumber variable, it sets the i-th bit of currNumber to 1, this operation effectively accumulates the state of each button press in the currNumber variable.

![Screenshot 2024-05-17 152739](https://github.com/CarloB26/GuessingGame/assets/153125389/65d04332-4f88-44f2-ad2d-3d91c423577c)

if (currNumber == randNum) {: This line checks if the value of currNumber is equal to the value of randNum, if they are equal, it means the user has pressed the buttons in the correct sequence to match the randomly generated number.

randNum = random(1,31);: This line generates a new random number between 1 and 30 (inclusive) and assigns it to randNum, the range is chosen to avoid generating 0 because currNumber is reset to 0.