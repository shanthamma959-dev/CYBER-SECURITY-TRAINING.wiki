**CamPhish Tool**

CamPhish is a social engineering demonstration tool used in cyber security awareness training to
show how phishing attacks can attempt to capture camera access.

**Installation Steps**

• Open Kali Linux terminal.

• Update system: sudo apt update

• Install Git: sudo apt install git

• Clone repository: git clone https://github.com/techchipnet/CamPhish

• Navigate to directory: cd CamPhish

• Give permission: chmod +x camphish.sh

**Running the Tool**

• Run command: bash camphish.sh

• Choose tunnel option (Localhost / Ngrok / Cloudflare).

• A generated phishing URL will appear.

• When the link is opened and camera permission is allowed, the tool captures an image.

**Captured Images Location**

Captured images will be stored inside the CamPhish/images directory.

Note: This tool must be used only for ethical hacking education, cyber security awareness training,
and authorized testing environments.