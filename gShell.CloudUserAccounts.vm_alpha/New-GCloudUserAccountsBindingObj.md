# New-GCloudUserAccountsBindingObj

## SYNOPSIS
{{Fill in the Synopsis}}

## SYNTAX

```
New-GCloudUserAccountsBindingObj [[-Members] <System.Collections.Generic.IList`1[System.String]>]
 [[-Role] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
{{Fill in the Description}}

## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}

## PARAMETERS

### -Members
Specifies the identities requesting access for a Cloud Platform resource.
\`members\` can have the following values:

* \`allUsers\`: A special identifier that represents anyone who is on the internet; with or without a Google account.
* \`allAuthenticatedUsers\`: A special identifier that represents anyone who is authenticated with a Google account or a service account.
* \`user:{emailid}\`: An email address that represents a specific Google account. For example, \`alice@gmail.com\` or \`joe@example.com\`.
* \`serviceAccount:{emailid}\`: An email address that represents a service account. For example, \`my-other-app@appspot.gserviceaccount.com\`.
* \`group:{emailid}\`: An email address that represents a Google group. For example, \`admins@example.com\`.
* \`domain:{domain}\`: A Google Apps domain name that represents all the users of that domain. For example, \`google.com\` or \`example.com\`.

```yaml
Type: System.Collections.Generic.IList`1[System.String]
Parameter Sets: (All)
Aliases:

Required: False
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Role
Role that is assigned to \`members\`.
For example, \`roles/viewer\`, \`roles/editor\`, or \`roles/owner\`.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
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

## INPUTS

### System.Collections.Generic.IList`1[[System.String, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089]]
System.String


## OUTPUTS

### Google.Apis.CloudUserAccounts.vm_alpha.Data.Binding


## NOTES

## RELATED LINKS
