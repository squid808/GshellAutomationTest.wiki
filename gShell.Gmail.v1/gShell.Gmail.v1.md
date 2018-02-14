
# <a name="TopOfPage"></a> gShell.Gmail.v1
## Description
Access Gmail mailboxes including sending user email.

## Version: 1.30.1034-alpha01
This document is representative of gShell.Gmail.v1 (version 1.30.1034-alpha01), which is based on version 1.30.0.1034 of the Google.Apis.Gmail.v1 Client Library [available in Nuget](https://www.nuget.org/packages/Google.Apis.Gmail.v1/1.30.0.1034).

## Installation
For installation, please visit [gShell.Gmail.v1 in the PowerShell Gallery](https://www.powershellgallery.com/packages/gShell.Gmail.v1/1.30.1034-alpha01).

# <a name="ModuleList"></a>Cmdlet Index
## <a name="Users"></a>Users
[[GetProfile-GGmailV1Users]] - Gets the current user's Gmail profile.  
[[Stop-GGmailV1Users]] - Stop receiving push notifications for the given user mailbox.  
[[Watch-GGmailV1Users]] - Set up or update a push notification watch on the given user mailbox.  

## <a name="Users.Drafts"></a>Users.Drafts
[[Create-GGmailV1UsersDrafts]] - Creates a new draft with the DRAFT label.  
[[Delete-GGmailV1UsersDrafts]] - Immediately and permanently deletes the specified draft.  
[[Get-GGmailV1UsersDrafts]] - Gets the specified draft.  
[[List-GGmailV1UsersDrafts]] - Lists the drafts in the user's mailbox.  
[[Send-GGmailV1UsersDrafts]] - Sends the specified, existing draft to the recipients in the To, Cc, and Bcc headers.  
[[Update-GGmailV1UsersDrafts]] - Replaces a draft's content.  

## <a name="Users.History"></a>Users.History
[[List-GGmailV1UsersHistory]] - Lists the history of all changes to the given mailbox.  

## <a name="Users.Labels"></a>Users.Labels
[[Create-GGmailV1UsersLabels]] - Creates a new label.  
[[Delete-GGmailV1UsersLabels]] - Immediately and permanently deletes the specified label and removes it from any messages and threads that it is applied to.  
[[Get-GGmailV1UsersLabels]] - Gets the specified label.  
[[List-GGmailV1UsersLabels]] - Lists all labels in the user's mailbox.  
[[Patch-GGmailV1UsersLabels]] - Updates the specified label.  
[[Update-GGmailV1UsersLabels]] - Updates the specified label.  

## <a name="Users.Messages"></a>Users.Messages
[[BatchDelete-GGmailV1UsersMessages]] - Deletes many messages by message ID.  
[[BatchModify-GGmailV1UsersMessages]] - Modifies the labels on the specified messages.  
[[Delete-GGmailV1UsersMessages]] - Immediately and permanently deletes the specified message.  
[[Get-GGmailV1UsersMessages]] - Gets the specified message.  
[[Import-GGmailV1UsersMessages]] - Imports a message into only this user's mailbox, with standard email delivery scanning and classification similar to receiving via SMTP.  
[[Insert-GGmailV1UsersMessages]] - Directly inserts a message into only this user's mailbox similar to IMAP APPEND, bypassing most scanning and classification.  
[[List-GGmailV1UsersMessages]] - Lists the messages in the user's mailbox.  
[[Modify-GGmailV1UsersMessages]] - Modifies the labels on the specified message.  
[[Send-GGmailV1UsersMessages]] - Sends the specified message to the recipients in the To, Cc, and Bcc headers.  
[[Trash-GGmailV1UsersMessages]] - Moves the specified message to the trash.  
[[Untrash-GGmailV1UsersMessages]] - Removes the specified message from the trash.  

## <a name="Users.Messages.Attachments"></a>Users.Messages.Attachments
[[Get-GGmailV1UsersMessagesAttachments]] - Gets the specified message attachment.  

## <a name="Users.Settings"></a>Users.Settings
[[GetAutoForwarding-GGmailV1UsersSettings]] - Gets the auto-forwarding setting for the specified account.  
[[GetImap-GGmailV1UsersSettings]] - Gets IMAP settings.  
[[GetPop-GGmailV1UsersSettings]] - Gets POP settings.  
[[GetVacation-GGmailV1UsersSettings]] - Gets vacation responder settings.  
[[UpdateAutoForwarding-GGmailV1UsersSettings]] - Updates the auto-forwarding setting for the specified account.  
[[UpdateImap-GGmailV1UsersSettings]] - Updates IMAP settings.  
[[UpdatePop-GGmailV1UsersSettings]] - Updates POP settings.  
[[UpdateVacation-GGmailV1UsersSettings]] - Updates vacation responder settings.  

## <a name="Users.Settings.Filters"></a>Users.Settings.Filters
[[Create-GGmailV1UsersSettingsFilters]] - Creates a filter.  
[[Delete-GGmailV1UsersSettingsFilters]] - Deletes a filter.  
[[Get-GGmailV1UsersSettingsFilters]] - Gets a filter.  
[[List-GGmailV1UsersSettingsFilters]] - Lists the message filters of a Gmail user.  

## <a name="Users.Settings.ForwardingAddresses"></a>Users.Settings.ForwardingAddresses
[[Create-GGmailV1UsersSettingsForwardingAddresses]] - Creates a forwarding address.  
[[Delete-GGmailV1UsersSettingsForwardingAddresses]] - Deletes the specified forwarding address and revokes any verification that may have been required.  
[[Get-GGmailV1UsersSettingsForwardingAddresses]] - Gets the specified forwarding address.  
[[List-GGmailV1UsersSettingsForwardingAddresses]] - Lists the forwarding addresses for the specified account.  

## <a name="Users.Settings.SendAs"></a>Users.Settings.SendAs
[[Create-GGmailV1UsersSettingsSendAs]] - Creates a custom 'from' send-as alias.  
[[Delete-GGmailV1UsersSettingsSendAs]] - Deletes the specified send-as alias.  
[[Get-GGmailV1UsersSettingsSendAs]] - Gets the specified send-as alias.  
[[List-GGmailV1UsersSettingsSendAs]] - Lists the send-as aliases for the specified account.  
[[Patch-GGmailV1UsersSettingsSendAs]] - Updates a send-as alias.  
[[Update-GGmailV1UsersSettingsSendAs]] - Updates a send-as alias.  
[[Verify-GGmailV1UsersSettingsSendAs]] - Sends a verification email to the specified send-as alias address.  

## <a name="Users.Settings.SendAs.SmimeInfo"></a>Users.Settings.SendAs.SmimeInfo
[[Delete-GGmailV1UsersSettingsSendAsSmimeInfo]] - Deletes the specified S/MIME config for the specified send-as alias.  
[[Get-GGmailV1UsersSettingsSendAsSmimeInfo]] - Gets the specified S/MIME config for the specified send-as alias.  
[[Insert-GGmailV1UsersSettingsSendAsSmimeInfo]] - Insert (upload) the given S/MIME config for the specified send-as alias.  
[[List-GGmailV1UsersSettingsSendAsSmimeInfo]] - Lists S/MIME configs for the specified send-as alias.  
[[SetDefault-GGmailV1UsersSettingsSendAsSmimeInfo]] - Sets the default S/MIME config for the specified send-as alias.  

## <a name="Users.Threads"></a>Users.Threads
[[Delete-GGmailV1UsersThreads]] - Immediately and permanently deletes the specified thread.  
[[Get-GGmailV1UsersThreads]] - Gets the specified thread.  
[[List-GGmailV1UsersThreads]] - Lists the threads in the user's mailbox.  
[[Modify-GGmailV1UsersThreads]] - Modifies the labels applied to the thread.  
[[Trash-GGmailV1UsersThreads]] - Moves the specified thread to the trash.  
[[Untrash-GGmailV1UsersThreads]] - Removes the specified thread from the trash.  

## <a name="ObjectCmdlets"></a>New-Object Cmdlets  
These cmdlets provide easier access to objects you may need above.
[[New-GGmailAutoForwardingObj]]  
[[New-GGmailBatchDeleteMessagesRequestObj]]  
[[New-GGmailBatchModifyMessagesRequestObj]]  
[[New-GGmailDraftObj]]  
[[New-GGmailFilterActionObj]]  
[[New-GGmailFilterCriteriaObj]]  
[[New-GGmailFilterObj]]  
[[New-GGmailForwardingAddressObj]]  
[[New-GGmailImapSettingsObj]]  
[[New-GGmailLabelObj]]  
[[New-GGmailMessageObj]]  
[[New-GGmailMessagePartBodyObj]]  
[[New-GGmailMessagePartHeaderObj]]  
[[New-GGmailMessagePartObj]]  
[[New-GGmailModifyMessageRequestObj]]  
[[New-GGmailModifyThreadRequestObj]]  
[[New-GGmailPopSettingsObj]]  
[[New-GGmailSendAsObj]]  
[[New-GGmailSmimeInfoObj]]  
[[New-GGmailSmtpMsaObj]]  
[[New-GGmailVacationSettingsObj]]  
[[New-GGmailWatchRequestObj]]  

