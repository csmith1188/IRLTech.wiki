# JavaScript Interface
ArduinoNFC is a node.js http server meant to handle the inputs and requests of an HTML page and pass them to a physical Arduino which communicate with an NFC

# Setup
Assuming you followed Arduino RFID, your Arduino should already be set up.

Open VS Code

Go to the top left and click *file*. In the dropdown click *open folder* and find the folder *ArduinoNFC* that's located and open app.js

At the top left of VSCode, there are 3 dots that have lines through them. Hover your cursor over the middle (terminal) and click it.

In the new terminal at the top bar, check that you're in the terminal section.

Type "node app.js" into the terminal

# UI
Go to google or any search engine and type "127.0.0.1:5500" and you'll be taken to the UI

There are two text forms and buttons that submit the form their next to

Assuming your Arduino is plugged in and your NFC is in writing range, you can type whatever into the form next to the button that states "write"

The bottom text field only takes the commands of '0r', '1r', '2r', '3r', and 'read'

Whilst reading it will write what was read to the white box at the bottom