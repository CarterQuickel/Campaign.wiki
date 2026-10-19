<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Getting Started</span></h1><p><span>This guide explains how to install the project, configure the environment variables, and get the application running locally.</span></p><h2><span>1. Install Dependencies</span></h2><p><span>Open a terminal in the project's root directory and run:</span></p><pre><code><span>npm i</span></code></pre><p><span>This installs the dependencies listed in </span><code><span>package.json</span></code><span>.</span></p><h2><span>2. Create the Environment File</span></h2><p><span>Create a file named </span><code><span>.env</span></code><span> in the project's root directory. Add the following configuration:</span></p><pre><code><span>SESSION_SECRET='MadamHertaIsAPeerlessGemMadamHertaIsAnUnrivaledGeniusMadamHertaIsAnInimitableBeauty'

AUTH_URL='http://formbar.yorktechapps.com'
IP_ADDRESS='http://YOUR_IP'

OLLAMA_URL='http://172.16.3.168:11434'
OLLAMA_MODEL='llama3.2'

SMTP_PRIMARY_HOST='smtp.gmail.com'
SMTP_PRIMARY_PORT='587'
SMTP_PRIMARY_SECURE='false'
(ALTER THESE BOTTOM 3)
SMTP_PRIMARY_USER='your@gmail.com'
SMTP_PRIMARY_PASSWORD='gmail-app-password'
SMTP_PRIMARY_FROM='your@gmail.com'

SMTP_BACKUP_HOST='smtp.office365.com'
SMTP_BACKUP_PORT='587'
SMTP_BACKUP_SECURE='false'
(ALTER THESE BOTTOM 3)
SMTP_BACKUP_USER='your@outlook.com'
SMTP_BACKUP_PASSWORD='your-password-or-app-password'
SMTP_BACKUP_FROM='your@outlook.com'

RESET_BASE_URL='http://172.16.3.164:3000'</pre></code></span>

<h2><span>3. Start the Application</span></h2><p><span>After installing dependencies and configuring </span><code><span>.env</span></code><span>, start the application from the project's root directory.</span></p><p><span>For example:</span></p><pre><code><span>node app</span></code></pre><p><span>If your project uses a different entry point, adjust the command accordingly.</span></p></body></html><!--EndFragment-->
</body>
</html>