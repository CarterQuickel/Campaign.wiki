<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Getting Started</span></h1><p><span>This guide explains how to install the project, configure the environment variables, and get the application running locally.</span></p><h2><span>1. Install Dependencies</span></h2><p><span>Open a terminal in the project's root directory and run:</span></p><pre><code><span>npm i</span></code></pre><p><span>This installs the dependencies listed in </span><code><span>package.json</span></code><span>.</span></p><h2><span>2. Create the Environment File</span></h2><p><span>Create a file named </span><code><span>.env</span></code><span> in the project's root directory. Add the following configuration:</span></p><pre><code><span>SESSION_SECRET='MadamHertaIsAPeerlessGemMadamHertaIsAnUnrivaledGeniusMadamHertaIsAnInimitableBeauty'

AUTH_URL='http://formbar.yorktechapps.com'
IP_ADDRESS='http://YOUR_IP'

OLLAMA_URL='http://172.16.3.148:11434'
OLLAMA_MODEL='llama3.2'

STORY_CONTEXT_MAX_CHARS='50000'</span></code></pre><h3><span>Environment Variable Reference</span></h3>
Variable | Description
-- | --
SESSION_SECRET | Secret used to sign or secure session data. Keep this value private.
AUTH_URL | URL of the authentication server.
IP_ADDRESS | Base URL of the machine running the application. Replace YOUR_IP with your machine's IP address.
OLLAMA_URL | URL of the Ollama server hosting the AI model. This address may change.
OLLAMA_MODEL | Name of the Ollama model used to generate AI responses.
STORY_CONTEXT_MAX_CHARS | Maximum number of characters allowed in the story context sent to the AI. Currently set to 50000.

<h3><span>Configuration Notes</span></h3><p><code><strong><span>SESSION_SECRET</span></strong></code></p><p><span>Keep this value private and do not commit your </span><code><span>.env</span></code><span> file to GitHub. For production deployments, generate a unique, randomly generated secret.</span></p><p><code><strong><span>AUTH_URL</span></strong></code></p><p><span>The current authentication server is:</span></p><pre><code><span>http://formbar.yorktechapps.com</span></code></pre><p><span>Change this value if the authentication server changes.</span></p><p><code><strong><span>IP_ADDRESS</span></strong></code></p><p><span>Replace </span><code><span>YOUR_IP</span></code><span> with the IP address of the machine running the application.</span></p><p><span>For example:</span></p><pre><code><span>IP_ADDRESS='http://192.168.1.100'</span></code></pre><p><span>Use the appropriate address for your network. Other devices will need to be able to reach this address if they are accessing the application over your local network.</span></p><p><code><strong><span>OLLAMA_URL</span></strong></code></p><p><span>The current Ollama server is configured as:</span></p><pre><code><span>http://172.16.3.148:11434</span></code></pre><p><span>This is the address of the server hosting the AI model. If the server's address changes, update </span><code><span>OLLAMA_URL</span></code><span> accordingly.</span></p><p><code><strong><span>OLLAMA_MODEL</span></strong></code></p><p><span>The current model is:</span></p><pre><code><span>OLLAMA_MODEL='llama3.2'</span></code></pre><p><span>You can replace </span><code><span>llama3.2</span></code><span> with another model available on the configured Ollama server, provided the application and server support it.</span></p><p><code><strong><span>STORY_CONTEXT_MAX_CHARS</span></strong></code></p><p><span>The current story context limit is:</span></p><pre><code><span>STORY_CONTEXT_MAX_CHARS='50000'</span></code></pre><p><span>This setting specifies a maximum of 50,000 characters for the story context, assuming the application uses this variable to limit the context it sends to the AI. Adjust the value if you need to change how much story history is available to the model.</span></p><h2><span>3. Start the Application</span></h2><p><span>After installing dependencies and configuring </span><code><span>.env</span></code><span>, start the application from the project's root directory.</span></p><p><span>For example:</span></p><pre><code><span>node app</span></code></pre><p><span>If your project uses a different entry point, adjust the command accordingly.</span></p><h2><span>4. Troubleshooting</span></h2><h3><span>The application cannot connect to Ollama</span></h3></body></html><!--EndFragment-->
</body>
</html>