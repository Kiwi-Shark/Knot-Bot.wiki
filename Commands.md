Knot Bot offers a handful of commands intended to bring some basic Bracelet Book features right into Discord. View pattern info, previews, and more. The command prefix for Knot Bot is "kb:" and is not changeable.  
  
# Bracelets
**id**  
Syntax: `kb:[id|ID|Id] <BB Pattern #ID>`  
This command is the more detailed option for looking at BB patterns.  
Provide a valid pattern ID from Bracelet Book and Knot Bot will return an embed message detailing information on the pattern. This includes the BB user that uploaded the pattern, a link to the pattern's BB page, the number of variations, the dimensions, the string count, the number of colors, an image preview, and a knotting preview.  
  
**pre**  
Syntax: `kb:[pre|Pre] <BB Pattern #ID>`  
This command is the less detailed option for looking at BB patterns.  
Provide a valid pattern ID from Bracelet Book and Knot Bot will return an embed message with a preview image of the pattern. It also includes the BB user that uploaded the pattern and a link to the pattern's BB page.
  
**pic**  
Syntax: `kb:[pic|Pic] <BB Pattern #ID>`  
This command shows a user-submitted photo of the provided pattern, if available.  
Provide a valid pattern ID from Bracelet Book and Knot Bot will return an embed message with a random picture of the completed pattern submitted by a BB user if any have been uploaded. It also includes the BB user that uploaded the pattern, a link to the pattern's BB page, the username of whoever uploaded the photo, and the number of photos uploaded for that pattern.  
  
# Utility
**dupe**  
Syntax: `kb:dupe <Original BB Pattern ID> <Duplicate Pattern ID>`  
This command allows users to make a "report" message for duplicate patterns on Bracelet Book for moderators to review.  
Provide two valid patterns IDs, the original followed by the duplicate, and Knot Bot will return an embed message with the user's BB username, and links to the original and duplicate patterns. If the user's BB username is not already on file, Knot Bot will prompt the user to provide it so that it can be included in the report and is then stored for any potential future reports made by the same user.  
  
**user**  
Syntax: `kb:user <BB Username>`  
This command allows users to have Knot Bot store their Bracelet Book username for use in other functionality.  
Provide your BB username so that it can be called upon later. The currently stored username can be overwritten by just running the command again with a new username. Currently this is only used for the duplicate report command but may be expanded in the future.  
  
# Other  
**blocks**  
Syntax: `kb:blocks`  
This command allows users to see live information on my personal Minecraft server.
Knot Bot will return an embed message with the IP address and port of the server, the current number of players online, the latency, and the game version.
