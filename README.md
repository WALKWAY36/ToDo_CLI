# ToDo CLI


## Cloning

```bash
git clone https://github.com/WALKWAY36/ToDo_CLI.git
cd ToDo_CLI
go mod download
go run ./ <commands>
```
___

## Commands 

```bash
-add string
    Add a new todo specify title
-del int
    Specify a todo by index to delete (default -1)
-edit string
    Edit a todo by index & specify a new title. id:new_title
-list
    List all todos
-toggle int
    Specify a todo by index to togle (default -1)
```
___

## Build 

### for Windows amd64 architecture

```bash
GOOS=windows GOARCH=amd64 go build -o ./todo.exe
```

### for Linux

go build -o ./todo

___

