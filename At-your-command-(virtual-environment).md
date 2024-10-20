## Setting up your virtual environment


### For Mac OS
`brew install python3`


### For Windows

Install WSL 




***
### Troubleshooting

Getting the "zsh: command not found: python" error? 


### For Linux/WSL
```
export PATH="$PATH:/usr/bin/python3"
echo 'export PATH=$PATH:$HOME/go/bin' >> ~/.bashrc
```
### next, reload your shell configuration
```
source ~/.bashrc
```


### For Mac OS
```
echo 'alias python=/usr/bin/python3' >> ~/.zshrc
```

### next, reload your shell configuration
```
source ~/.zshrc
```

### WSL VSCode 
```
export PATH="$PATH:/mnt/c/Users/<user.name>/AppData/Local/Programs/Microsoft VS Code/bin"
```
