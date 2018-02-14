# Import-GGmailV1UsersMessages

## SYNOPSIS
Imports a message into only this user's mailbox, with standard email delivery scanning and classification similar to receiving via SMTP.

## SYNTAX

## DESCRIPTION
Imports a message into only this user's mailbox, with standard email delivery scanning and classification similar to receiving via SMTP.
Does not send a message.

## EXAMPLES

### EXAMPLE 1
```
PS C:\> Import-GGmailV1UsersMessages -UserId $SomeUserIdStringObj -Body (New-GGmailMessageObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Import-GGmailV1UsersMessages -UserId $SomeUserIdStringObj -SourceFilePath $SomeSourceFilePathStringObj -Body (New-GGmailMessageObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 3
```
PS C:\> Import-GGmailV1UsersMessages -UserId $SomeUserIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 4
```
PS C:\> Import-GGmailV1UsersMessages -UserId $SomeUserIdStringObj -SourceFilePath $SomeSourceFilePathStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

## PARAMETERS

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable.
For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### Google.Apis.Gmail.v1.UsersResource.MessagesResource.ImportMediaUpload.AltEnum

### Google.Apis.Gmail.v1.Data.Message
An object of type Google.Apis.Gmail.v1.Data.Message

### System.Boolean
Mark the email as permanently deleted (not TRASH) and only visible in Google Vault to a Vault administrator.
Only used for G Suite accounts.

### System.Boolean
Mark the email as permanently deleted (not TRASH) and only visible in Google Vault to a Vault administrator.
Only used for G Suite accounts.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.UInt64
The ID of the last history record that modified this message.

### System.String
The immutable ID of the message.

### System.Int64
The internal message creation timestamp (epoch ms), which determines ordering in the inbox.
For normal SMTP-received email, this represents the time the message was originally accepted by Google, which is more reliable than the Date header.
However, for API-migrated mail, it can be configured by client to be based on the Date header.

### Google.Apis.Gmail.v1.UsersResource.MessagesResource.ImportRequest.InternalDateSourceEnum
Source for Gmail's internal date of the message.

### IList<string>
List of IDs of labels applied to this message.

### Google.Apis.Gmail.v1.UsersResource.MessagesResource.ImportMediaUpload.InternalDateSourceEnum
Source for Gmail's internal date of the message.

### System.Boolean
Ignore the Gmail spam classifier decision and never mark this email as SPAM in the mailbox.

### System.Boolean
Ignore the Gmail spam classifier decision and never mark this email as SPAM in the mailbox.

### Google.Apis.Gmail.v1.Data.MessagePart
The parsed email structure in the message parts.

### System.Boolean
Process calendar invites in the email and add any extracted meetings to the Google Calendar for this user.

### System.Boolean
Process calendar invites in the email and add any extracted meetings to the Google Calendar for this user.

### System.String
The entire email message in an RFC 2822 formatted and base64url encoded string.
Returned in messages.get and drafts.get responses when the format=RAW parameter is supplied.

### System.Int32
Estimated size in bytes of the message.

### System.String
A short part of the message text.

### System.String
The path of the target file to upload, including filename and extension.

### System.String
The email account to be targeted by the service account.

### System.String
The ID of the thread the message belongs to.
To add a message or draft to a thread, the following criteria must be met:

- The requested threadId must be specified on the Message or Draft.Message you supply with your request.
- The References and In-Reply-To headers must be set in compliance with the RFC 2822 standard.
- The Subject headers must match.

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

