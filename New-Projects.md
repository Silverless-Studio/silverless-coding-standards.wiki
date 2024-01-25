# Creating a new project based on the Component Library
1. Clone the component library within WP Engine
2. Ensure your local copy of the Component Library is up to date (git)
3. Download your cloned website using Local
4. Copy files from your local Component Library into your newly cloned website excluding the .git folder
5. Update the .github/deploy-wpengine.yml file by changing the WPE_ENV variable to your new website environment (can be found in WP Engine)
6. In VS Code, click the "Publish Repository" button, give it a nice name (hyphenated & lowercase) and choose private 
7. Go to GitHub and transfer the ownership of the newly created repo to the Silverless-Studio organisation