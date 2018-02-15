# <a name="topofpage"></a>Insert-GGmailV1UsersSettingsSendAsSmimeInfo
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Insert (upload) the given S/MIME config for the specified send-as alias.  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

### WithBody (Default)
```
Insert-GGmailV1UsersSettingsSendAsSmimeInfo [-UserId] <String> [-SendAsEmail] <String> [-Body] <SmimeInfo>
 [-StandardQueryParams <GmailStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
Insert-GGmailV1UsersSettingsSendAsSmimeInfo [-UserId] <String> [-SendAsEmail] <String>
 [-EncryptedKeyPassword <String>] [-Expiration <Int64>] [-Id <String>] [-IsDefault <Boolean>]
 [-IssuerCn <String>] [-Pem <String>] [-Pkcs12 <String>] [-StandardQueryParams <GmailStandardQueryParameters>]
 [[-TargetUserEmail] <String>] [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Insert (upload) the given S/MIME config for the specified send-as alias.
Note that pkcs12 format is required for the key.  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> Insert-GGmailV1UsersSettingsSendAsSmimeInfo -UserId $SomeUserIdStringObj -SendAsEmail $SomeSendAsEmailStringObj -Body (New-GGmailSmimeInfoObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Insert-GGmailV1UsersSettingsSendAsSmimeInfo -UserId $SomeUserIdStringObj -SendAsEmail $SomeSendAsEmailStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -Body
An object of type Google.Apis.Gmail.v1.Data.SmimeInfo

```yaml
Type: SmimeInfo
Parameter Sets: WithBody
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -EncryptedKeyPassword
Encrypted key password, when key is encrypted.

```yaml
Type: String
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Expiration
When the certificate expires (in milliseconds since epoch).

```yaml
Type: Int64
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -GAuthId
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Id
The immutable ID for the SmimeInfo.

```yaml
Type: String
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -IsDefault
Whether this SmimeInfo is the default one for this user's send-as address.

```yaml
Type: Boolean
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -IssuerCn
The S/MIME certificate issuer's common name.

```yaml
Type: String
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Pem
PEM formatted X509 concatenated certificate string (standard base64 encoding).
Format used for returning key, which includes public key as well as certificate chain (not private key).

```yaml
Type: String
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Pkcs12
PKCS#12 format containing a single private/public key pair and certificate chain.
This format is only accepted from client for creating a new SmimeInfo and is never returned, because the private key is not intended to be exported.
PKCS#12 may be encrypted, in which case encryptedKeyPassword should be set appropriately.

```yaml
Type: String
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -SendAsEmail
The email address that appears in the 'From:' header for mail sent using this alias.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 2
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -StandardQueryParams
The standard query parameters for this Api, created with New-GGmailStandardQueryParameters or by creating a new object of type gShell.Gmail.v1.GmailStandardQueryParameters

```yaml
Type: GmailStandardQueryParameters
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -TargetUserEmail
The email account to be targeted by the service account.

```yaml
Type: String
Parameter Sets: (All)
Aliases: ServiceAccountTarget

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -UserId
The user's email address.
The special value me can be used to indicate the authenticated user.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 4
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Confirm
Prompts you for confirmation before running the cmdlet.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: cf

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -WhatIf
Shows what would happen if the cmdlet runs.
The cmdlet is not run.

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases: wi

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable.
For more information, see about_CommonParameters (http://go.microsoft.com/fwlink/?LinkID=113216).  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### Google.Apis.Gmail.v1.Data.SmimeInfo
An object of type Google.Apis.Gmail.v1.Data.SmimeInfo

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
The email address that appears in the 'From:' header for mail sent using this alias.

### System.String
The email account to be targeted by the service account.

### System.String
The user's email address.
The special value me can be used to indicate the authenticated user.  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[Delete-GGmailV1UsersSettingsSendAsSmimeInfo]]  
[[Get-GGmailV1UsersSettingsSendAsSmimeInfo]]  
[[List-GGmailV1UsersSettingsSendAsSmimeInfo]]  
[[SetDefault-GGmailV1UsersSettingsSendAsSmimeInfo]]

<sub>[Back To Top](#topofpage) | [[gShell.Gmail.v1 Index|gShell.Gmail.v1]] | [[API Modules Index|ModulesIndex]]</sub>



