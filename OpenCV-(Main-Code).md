# Purpose
The goal of using OpenCV is to ultimately identify pogs, what pog it is, and if a pog is flipped or not. This is ultimately for Poke Pucks, for its live games so that it can be streamed.

# Setup
Download or fork all code within the *OpenCV* folder.

Open VSCode

Download node_modules with ‘npm i’.

An error will be listed however this will not cause issues later

Run server with ‘node server.js’.

# Operating Instructions 
The server will be on port 3000, use “ http://localhost:3000/ ” to view the hosted server.

When on the server, you will be asked if you want to allow this page to use your camera. Select the desired camera, then click allow, within a few seconds, the cameras will start to display their feed.

The top left camera is a live feed with no filters.

The top right camera is a filtered feed, that shows the user exactly what is being used in the process of detecting circles; It is updated every half second.

The bottom left camera is a filtered feed, that shows the user the results of detecting circles without any other filters; It is updated every half second.

# Code Explanation 
| Snippet | Explanation |
| --- | --- |
| git status | List all new or modified files |
| git diff | Show file differences that haven't been staged |

