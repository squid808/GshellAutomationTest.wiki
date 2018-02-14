# Update-GGmailV1UsersDrafts

## SYNOPSIS
Replaces a draft's content.

## SYNTAX

## DESCRIPTION
Replaces a draft's content.

## EXAMPLES

### EXAMPLE 1
```
PS C:\> Update-GGmailV1UsersDrafts -UserId $SomeUserIdStringObj -Id $SomeIdStringObj -Body (New-GGmailDraftObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Update-GGmailV1UsersDrafts -UserId $SomeUserIdStringObj -Id $SomeIdStringObj -SourceFilePath $SomeSourceFilePathStringObj -Body (New-GGmailDraftObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 3
```
PS C:\> Update-GGmailV1UsersDrafts -UserId $SomeUserIdStringObj -Id $SomeIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 4
```
PS C:\> Update-GGmailV1UsersDrafts -UserId $SomeUserIdStringObj -Id $SomeIdStringObj -SourceFilePath $SomeSourceFilePathStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

## PARAMETERS

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable.
For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### Google.Apis.Gmail.v1.UsersResource.DraftsResource.UpdateMediaUpload.AltEnum

### Google.Apis.Gmail.v1.Data.Draft
An object of type Google.Apis.Gmail.v1.Data.Draft

### System.String
The immutable ID of the draft.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
The ID of the draft to update.

### System.String
The ID of the draft to update.

### Google.Apis.Gmail.v1.Data.Message
The message content of the draft.

### System.String
The path of the target file to upload, including filename and extension.

### System.String
The email account to be targeted by the service account.

### System.String
The user's email address.
The special value me can be used to indicate the authenticated user.

### System.String
The user's email address.
The special value me can be used to indicate the authenticated user.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

