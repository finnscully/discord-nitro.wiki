# discord-nitro Wiki

So its apparent that a lot of people are using discord-nitro now and some may not know entirely how to use it,
I've compiled some examples as to how discord-nitro can be used!


## Example 1; Discord bot
Discord bots are great and discord-nitro is very commonly used in bots,
An example of getting the bot to send a number of nitro codes to a channel where a command is ran is below
As discord-nitro sends codes in an array format, we can use the array function .join() to place them into a normal string,
Example:
```js
// Calls the npm package
const nitro = require("discord-nitro");

// The amount of codes you want to generate
let amtToGenerate = 5;

// This gets the 5 codes in array form and joins all elements of the array with \n (new line)
let codes = nitro(amtToGenerate).join("\n");

// This sends our codes to the channel where the message/command was sent
message.channel.send(codes);
```
This obviously wont just work on its own, you need to write the discord bot first and implement that into a command

## Example 2; Save to text file
Sometimes we just want nitro codes in a text file, and this does just that!
Example:
```js
//Calls the npm package aswell as the fs (FileService) package
const nitro = require("discord-nitro");
const fs = require("fs"); // You dont need to download this, it comes with node.js!

// The amount of codes you want to generate
let amtToGenerate = 10000;

// This gets the 10,000 codes in array form and once again joins all elements of the array with \n (new line)
let codes = nitro(amtToGenerate).join("\n");

// The name of the file you wish to save the codes to (The file doesnt have to exist already)
let fileName = "codes.txt";

// This creates a file containing the nitro codes
fs.writeFile(fileName, codes, (err) => {
  // If there is an error while creating the file the below line sends that error to your console
  if(err) console.log(err);
});
```

Thats all for now, if you have any other suggested uses you would want an example for, let me know!