# Setting up your first discord bot
## While this has changed over the years, the general process is still the same

### 1. Creating an application
- You're going to firstly navigate to the discord [developer portal](https://discord.com/developers/applications)
<img width="959" alt="image" src="https://github.com/user-attachments/assets/fcc4d933-6f22-497e-a197-01319afb49f7" />

_This is what you should see_
- Now let's navigate to the button at the top right labeled "New application" 

- Let's give it a name! I chose "Iron Nugget" for the purposes of this demo
- Then once you're done, press "Create" just below that
- Now you'll be taken to a page like this : 
![image](https://github.com/user-attachments/assets/f4a7aa5b-e543-46e8-9819-7d089f24669a)

### 2. Setting up the application and getting the needed information from it
[THIS IS ONLY FOR THOSE DEPLOYING NUGGET FLEETS]
- Firstly let's navigate to "OAuth2" page
![image](https://github.com/user-attachments/assets/87a89aed-0bb2-43f2-b38c-c5c1351b2a10)
- Copy "Client ID" and get "Client Secret"
(Keep these safe, especially Client Secret" <3)
- Then scroll down to the "Redirects", press "Add Redirect"
- Put in "http://localhost:5000/auth/callback" (Or whatever port your nugget panel is running on)
(We're doing this because for nugget panel to get your profile picture and username it must be 'oauth'd' into your account) # todo work on the wording here
- Then, scroll down to the "OAuth2 URL Generator", nugget panel only needs basic information to style the page neatly, only press 'identify' and 'bot'
![image](https://github.com/user-attachments/assets/02313e68-8d8d-4d57-b04e-ee24c2ca7d65)
- Now scroll down to the "Select Redirect URL" drop down, then select the url we entered earlier (http://localhost:5000/auth/callback)
- Locate "Bot permissions", only turn on "Send messages" "Embed messages" "Attach Files" "Read message history" "Connect" "Speak"
- Discord has now generated a url for you, keep this handy!

### 3. Setting up the Bot
- Let's navigate to the "Bot" page from the side bar
![image](https://github.com/user-attachments/assets/2ec42b5d-b641-4a41-9bcb-dd3f6e1eace3)
- let's get the discord bot's token by pressing "reset token" and copying it to our clip board. (keep this safe, dont let anyone else get it!)



# TODO THOSE ONLY DEPLOYING ONE NUGGET
# also need to do the code for it
