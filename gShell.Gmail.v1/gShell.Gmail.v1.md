
# <a name="topofpage"></a> gShell.Gmail.v1
## Description
Access Gmail mailboxes including sending user email.

## Version: 1.322.1139-alpha01
This document is representative of gShell.Gmail.v1 (version 1.322.1139-alpha01), which is based on version 1.32.2.1139 of the Google.Apis.Gmail.v1 Client Library [available in Nuget](https://www.nuget.org/packages/Google.Apis.Gmail.v1/1.32.2.1139).

## Installation
For installation, please visit [gShell.Gmail.v1 in the PowerShell Gallery](https://www.powershellgallery.com/packages/gShell.Gmail.v1/1.322.1139-alpha01).

# <a name="methodcmdlets"></a>Cmdlet Index
## <a name="Users"></a>Users
<dl>
  <dt>[[GetProfile-GGmailV1Users]]</dt>    <dd>Gets the current user's Gmail profile.</dd>
  <dt>[[Stop-GGmailV1Users]]</dt>    <dd>Stop receiving push notifications for the given user mailbox.</dd>
  <dt>[[Watch-GGmailV1Users]]</dt>    <dd>Set up or update a push notification watch on the given user mailbox.</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="Users.Drafts"></a>Users.Drafts
<dl>
  <dt>[[Create-GGmailV1UsersDrafts]]</dt>    <dd>Creates a new draft with the DRAFT label.</dd>
  <dt>[[Delete-GGmailV1UsersDrafts]]</dt>    <dd>Immediately and permanently deletes the specified draft.</dd>
  <dt>[[Get-GGmailV1UsersDrafts]]</dt>    <dd>Gets the specified draft.</dd>
  <dt>[[List-GGmailV1UsersDrafts]]</dt>    <dd>Lists the drafts in the user's mailbox.</dd>
  <dt>[[Send-GGmailV1UsersDrafts]]</dt>    <dd>Sends the specified, existing draft to the recipients in the To, Cc, and Bcc headers.</dd>
  <dt>[[Update-GGmailV1UsersDrafts]]</dt>    <dd>Replaces a draft's content.</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="Users.History"></a>Users.History
<dl>
  <dt>[[List-GGmailV1UsersHistory]]</dt>    <dd>Lists the history of all changes to the given mailbox.</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="Users.Labels"></a>Users.Labels
<dl>
  <dt>[[Create-GGmailV1UsersLabels]]</dt>    <dd>Creates a new label.</dd>
  <dt>[[Delete-GGmailV1UsersLabels]]</dt>    <dd>Immediately and permanently deletes the specified label and removes it from any messages and threads that it is applied to.</dd>
  <dt>[[Get-GGmailV1UsersLabels]]</dt>    <dd>Gets the specified label.</dd>
  <dt>[[List-GGmailV1UsersLabels]]</dt>    <dd>Lists all labels in the user's mailbox.</dd>
  <dt>[[Patch-GGmailV1UsersLabels]]</dt>    <dd>Updates the specified label.</dd>
  <dt>[[Update-GGmailV1UsersLabels]]</dt>    <dd>Updates the specified label.</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="Users.Messages"></a>Users.Messages
<dl>
  <dt>[[BatchDelete-GGmailV1UsersMessages]]</dt>    <dd>Deletes many messages by message ID.</dd>
  <dt>[[BatchModify-GGmailV1UsersMessages]]</dt>    <dd>Modifies the labels on the specified messages.</dd>
  <dt>[[Delete-GGmailV1UsersMessages]]</dt>    <dd>Immediately and permanently deletes the specified message.</dd>
  <dt>[[Get-GGmailV1UsersMessages]]</dt>    <dd>Gets the specified message.</dd>
  <dt>[[Import-GGmailV1UsersMessages]]</dt>    <dd>Imports a message into only this user's mailbox, with standard email delivery scanning and classification similar to receiving via SMTP.</dd>
  <dt>[[Insert-GGmailV1UsersMessages]]</dt>    <dd>Directly inserts a message into only this user's mailbox similar to IMAP APPEND, bypassing most scanning and classification.</dd>
  <dt>[[List-GGmailV1UsersMessages]]</dt>    <dd>Lists the messages in the user's mailbox.</dd>
  <dt>[[Modify-GGmailV1UsersMessages]]</dt>    <dd>Modifies the labels on the specified message.</dd>
  <dt>[[Send-GGmailV1UsersMessages]]</dt>    <dd>Sends the specified message to the recipients in the To, Cc, and Bcc headers.</dd>
  <dt>[[Trash-GGmailV1UsersMessages]]</dt>    <dd>Moves the specified message to the trash.</dd>
  <dt>[[Untrash-GGmailV1UsersMessages]]</dt>    <dd>Removes the specified message from the trash.</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="Users.Messages.Attachments"></a>Users.Messages.Attachments
<dl>
  <dt>[[Get-GGmailV1UsersMessagesAttachments]]</dt>    <dd>Gets the specified message attachment.</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="Users.Settings"></a>Users.Settings
<dl>
  <dt>[[GetAutoForwarding-GGmailV1UsersSettings]]</dt>    <dd>Gets the auto-forwarding setting for the specified account.</dd>
  <dt>[[GetImap-GGmailV1UsersSettings]]</dt>    <dd>Gets IMAP settings.</dd>
  <dt>[[GetPop-GGmailV1UsersSettings]]</dt>    <dd>Gets POP settings.</dd>
  <dt>[[GetVacation-GGmailV1UsersSettings]]</dt>    <dd>Gets vacation responder settings.</dd>
  <dt>[[UpdateAutoForwarding-GGmailV1UsersSettings]]</dt>    <dd>Updates the auto-forwarding setting for the specified account.</dd>
  <dt>[[UpdateImap-GGmailV1UsersSettings]]</dt>    <dd>Updates IMAP settings.</dd>
  <dt>[[UpdatePop-GGmailV1UsersSettings]]</dt>    <dd>Updates POP settings.</dd>
  <dt>[[UpdateVacation-GGmailV1UsersSettings]]</dt>    <dd>Updates vacation responder settings.</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="Users.Settings.Filters"></a>Users.Settings.Filters
<dl>
  <dt>[[Create-GGmailV1UsersSettingsFilters]]</dt>    <dd>Creates a filter.</dd>
  <dt>[[Delete-GGmailV1UsersSettingsFilters]]</dt>    <dd>Deletes a filter.</dd>
  <dt>[[Get-GGmailV1UsersSettingsFilters]]</dt>    <dd>Gets a filter.</dd>
  <dt>[[List-GGmailV1UsersSettingsFilters]]</dt>    <dd>Lists the message filters of a Gmail user.</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="Users.Settings.ForwardingAddresses"></a>Users.Settings.ForwardingAddresses
<dl>
  <dt>[[Create-GGmailV1UsersSettingsForwardingAddresses]]</dt>    <dd>Creates a forwarding address.</dd>
  <dt>[[Delete-GGmailV1UsersSettingsForwardingAddresses]]</dt>    <dd>Deletes the specified forwarding address and revokes any verification that may have been required.</dd>
  <dt>[[Get-GGmailV1UsersSettingsForwardingAddresses]]</dt>    <dd>Gets the specified forwarding address.</dd>
  <dt>[[List-GGmailV1UsersSettingsForwardingAddresses]]</dt>    <dd>Lists the forwarding addresses for the specified account.</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="Users.Settings.SendAs"></a>Users.Settings.SendAs
<dl>
  <dt>[[Create-GGmailV1UsersSettingsSendAs]]</dt>    <dd>Creates a custom 'from' send-as alias.</dd>
  <dt>[[Delete-GGmailV1UsersSettingsSendAs]]</dt>    <dd>Deletes the specified send-as alias.</dd>
  <dt>[[Get-GGmailV1UsersSettingsSendAs]]</dt>    <dd>Gets the specified send-as alias.</dd>
  <dt>[[List-GGmailV1UsersSettingsSendAs]]</dt>    <dd>Lists the send-as aliases for the specified account.</dd>
  <dt>[[Patch-GGmailV1UsersSettingsSendAs]]</dt>    <dd>Updates a send-as alias.</dd>
  <dt>[[Update-GGmailV1UsersSettingsSendAs]]</dt>    <dd>Updates a send-as alias.</dd>
  <dt>[[Verify-GGmailV1UsersSettingsSendAs]]</dt>    <dd>Sends a verification email to the specified send-as alias address.</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="Users.Settings.SendAs.SmimeInfo"></a>Users.Settings.SendAs.SmimeInfo
<dl>
  <dt>[[Delete-GGmailV1UsersSettingsSendAsSmimeInfo]]</dt>    <dd>Deletes the specified S/MIME config for the specified send-as alias.</dd>
  <dt>[[Get-GGmailV1UsersSettingsSendAsSmimeInfo]]</dt>    <dd>Gets the specified S/MIME config for the specified send-as alias.</dd>
  <dt>[[Insert-GGmailV1UsersSettingsSendAsSmimeInfo]]</dt>    <dd>Insert (upload) the given S/MIME config for the specified send-as alias.</dd>
  <dt>[[List-GGmailV1UsersSettingsSendAsSmimeInfo]]</dt>    <dd>Lists S/MIME configs for the specified send-as alias.</dd>
  <dt>[[SetDefault-GGmailV1UsersSettingsSendAsSmimeInfo]]</dt>    <dd>Sets the default S/MIME config for the specified send-as alias.</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="Users.Threads"></a>Users.Threads
<dl>
  <dt>[[Delete-GGmailV1UsersThreads]]</dt>    <dd>Immediately and permanently deletes the specified thread.</dd>
  <dt>[[Get-GGmailV1UsersThreads]]</dt>    <dd>Gets the specified thread.</dd>
  <dt>[[List-GGmailV1UsersThreads]]</dt>    <dd>Lists the threads in the user's mailbox.</dd>
  <dt>[[Modify-GGmailV1UsersThreads]]</dt>    <dd>Modifies the labels applied to the thread.</dd>
  <dt>[[Trash-GGmailV1UsersThreads]]</dt>    <dd>Moves the specified thread to the trash.</dd>
  <dt>[[Untrash-GGmailV1UsersThreads]]</dt>    <dd>Removes the specified thread from the trash.</dd>
</dl>

<sub>[Back To Top](#topofpage) | [[API Modules Index|ModulesIndex]]</sub>

## <a name="objectcmdlets"></a>New-Object Cmdlets  
These cmdlets provide easier access to objects you may need above.  
* [[New-GGmailAutoForwardingObj]]  
* [[New-GGmailBatchDeleteMessagesRequestObj]]  
* [[New-GGmailBatchModifyMessagesRequestObj]]  
* [[New-GGmailDraftObj]]  
* [[New-GGmailFilterActionObj]]  
* [[New-GGmailFilterCriteriaObj]]  
* [[New-GGmailFilterObj]]  
* [[New-GGmailForwardingAddressObj]]  
* [[New-GGmailImapSettingsObj]]  
* [[New-GGmailLabelColorObj]]  
* [[New-GGmailLabelObj]]  
* [[New-GGmailMessageObj]]  
* [[New-GGmailMessagePartBodyObj]]  
* [[New-GGmailMessagePartHeaderObj]]  
* [[New-GGmailMessagePartObj]]  
* [[New-GGmailModifyMessageRequestObj]]  
* [[New-GGmailModifyThreadRequestObj]]  
* [[New-GGmailPopSettingsObj]]  
* [[New-GGmailSendAsObj]]  
* [[New-GGmailSmimeInfoObj]]  
* [[New-GGmailSmtpMsaObj]]  
* [[New-GGmailVacationSettingsObj]]  
* [[New-GGmailWatchRequestObj]]  

