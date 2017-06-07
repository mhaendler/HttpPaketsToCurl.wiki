# How to use the Converter

1. Start a sesson in your firefox browser and open the Live HTTP Header Addon
2. Log the requests you want to simulate later via script
3. Save the logged pakets into a file
4. Start the "HttpToPhp.php" Site
5. Upload the logged paket file and submit the page
6. The script automatically creates a File called "Bot.php" which simulates the uploaded HTTP pakets
7. Put the created Bot.php into your directory 
8. To run the code there has to be the "lib/SimpleCurl.php" in the directory
9. `php Bot.php`



