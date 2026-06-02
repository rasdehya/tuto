# Ollama

## Installation

curl -fsSL https://ollama.com/install.sh | sh

## Post install tweaks

    useradd $NAME_OF_USER ollama
    systemctl edit ollama.service 
> 

    [Service]
    Environment="OLLAMA_HOST=0.0.0.0"
    Environment="OLLAMA_MODELS=~/AI/models"
> 

    systemctl daemon-reload
    systemctl restart ollama
