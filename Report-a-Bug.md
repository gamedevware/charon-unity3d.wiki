Sending bug reports/queries/feedback to the developer.

```
Charon.exe SERVER REPORTISSUE --reporter my_mail@example.com --type Improvement --description "Please add new X to Y" --attachments myfile.jpg myfile2.jpg

# or start in interactive mode
Charon.exe SERVER REPORTISSUE
```

## Command parameters

### --reporter (required)  
Type: string
Description: Name of the reporter. Leave your email if you expect a response.
  
### --type (required)  
Type: Bug | NewFeature | Improvement | Question
Description: Message type.
  
### --description (required)  
Type: string
Description: Message description. Use quotation marks if your string contains spaces.
  
### --attachments
Type: list of files  
Description: Path to files illustrating your issue/feedback.  
Files are auto-compressed by gzip before sending to server.  
20 MBytes max (after compression).  