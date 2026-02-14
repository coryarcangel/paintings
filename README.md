# Are.na to Twitter Bot

## Setup Instructions

1. **Clone the Repository**  
   Use the following command to clone the repository:
   ```bash
   git clone https://github.com/coryarcangel/paintings.git
   ```

2. **Install Dependencies**  
   Navigate to the project directory and install the required dependencies:
   ```bash
   cd paintings
   npm install
   ```

3. **Configuration**  
   Create a configuration file (.env) in the root directory and add the following variables:
   ```
   ARENA_API_KEY=your_are.na_api_key
   TWITTER_API_KEY=your_twitter_api_key
   TWITTER_API_SECRET=your_twitter_api_secret
   TWITTER_ACCESS_TOKEN=your_twitter_access_token
   TWITTER_ACCESS_TOKEN_SECRET=your_twitter_access_token_secret
   ```

4. **Run the Bot**  
   Start the bot using:
   ```bash
   npm start
   ```

5. **Usage**  
   The bot will automatically fetch updates from Are.na and post them to Twitter according to the schedule defined in the code.

## Contributing  
Feel free to open issues or submit pull requests for any enhancements or bug fixes!  

## License  
This project is licensed under the MIT License.