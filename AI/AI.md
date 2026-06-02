# Antigravity

## Add the repository to sources.list.d

sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://us-central1-apt.pkg.dev/doc/repo-signing-key.gpg | \
  sudo gpg --dearmor --yes -o /etc/apt/keyrings/antigravity-repo-key.gpg
echo "deb [signed-by=/etc/apt/keyrings/antigravity-repo-key.gpg] https://us-central1-apt.pkg.dev/projects/antigravity-auto-updater-dev/ antigravity-debian main" | \
  sudo tee /etc/apt/sources.list.d/antigravity.list > /dev/null

## Update the package cache

sudo apt update

## Install the package

sudo apt install antigravity



# Opencode

curl -fsSL https://opencode.ai/install | bash && bash



# Copaw

curl -fsSL https://copaw.agentscope.io/install.sh | bash -s -- --extras ollama && bash
copaw init 


# Ollama

curl -fsSL https://ollama.com/install.sh | sh

