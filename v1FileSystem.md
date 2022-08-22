**await must be used before any rp_ fuction**

# FileSystem

### reads a file and returns value
### rp_readFile(file)
`await rp_readFile("hello.txt")`

### deletes specified directory
### rp_removeDir(Dir)
`await rp_removeDir("C:/bin")`

### Deletes a file
### rp_removeFile(filename)
`await rp_removeFile("1.txt")`

### Creates a file with content
### rp_writeFile(filename, content)
`await rp_writeFile("1.txt", "the first file")`

### Creates a file without writing to it
### rp_createFile(filename)
`await rp_createFile("hello.txt")`

### writes to a file that has been created
### rp_writeToFile(file, content)
`await rp_writeToFile("hello.txt", "Hello World")`


