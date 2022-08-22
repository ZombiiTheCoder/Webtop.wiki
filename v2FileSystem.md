**await must be used before any function**

# FileSystem

### reads a file and returns value
### FileSys_ReadFile(file)
`await FileSys_ReadFile("hello.txt")`

### deletes specified directory
### FileSys_RemoveDirectory(Dir)
`await FileSys_RemoveDirectory("C:/bin")`

### Deletes a file
### FileSys_RemoveFile(filename)
`await FileSys_RemoveFile("1.txt")`

### Creates a file with content
### FileSys_WriteFile(filename, content)
`await FileSys_WriteFile("1.txt", "the first file")`

### Creates a file without writing to it
### FileSys_CreateFile(filename)
`await FileSys_CreateFile("hello.txt")`

### writes to a file that has been created
### FileSys_WriteToFile(file, content)
`await FileSys_WriteToFile("hello.txt", "Hello World")`

### Checks if a file Exist
### FileSys_FileExist(filepath)
`await FileSys_FileExist("C:/File.file")`


