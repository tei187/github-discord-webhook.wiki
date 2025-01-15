# Installation

Follow these steps to install and set up the github-discord-webhook package:

1. Clone the repository:
   ```bash
   git clone https://github.com/tei187/github-discord-webhook.git
   ```
2. Navigate to the project directory:
   ```bash
   cd github-discord-webhook
   ```
3. Install whatswhat using Composer:
   ```bash
   composer install
   ```
4. (optional) Set up the default configuration, by using on of the associated composer scripts:
   a. overwriting existing configuration files:
   ```bash
   composer run-script default-config
   ```
   b. not oveerwriting existing configuration files:
   ```bash
   composer run-script default-config-dry
   ```
5. Move to configuration section.
