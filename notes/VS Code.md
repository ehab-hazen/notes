### Dev containers
1. To open a devcontainer, create a .devcontainer/devcontainer.json file at the root of project. Open the project in vs code and run `Reopen in container`
2. To open a devcontainer on a remote server, install necessary extensions and run `Connect to Host`, insert the ssh command and the remote password
3. To open a devcontainer on a remote server without vscode-server, create a new docker context:
	```bash
	 docker context create <name> --docker "host=ssh://t4"
	 docker context use <name>
	```
	Now docker will run on remote host. Now open the repo locally in a devcontainer and develop. All changes will be local ofcourse but docker will run on remote host