# <a name="topofpage"></a>Create-GPlaycustomappV1AccountsCustomApps
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Create and publish a new custom app.  
<sub>[Back To Top](#topofpage) | [[gShell.Playcustomapp.v1 Index|gShell.Playcustomapp.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

### WithBody (Default)
```
Create-GPlaycustomappV1AccountsCustomApps [-Account] <Int64> [-Body] <CustomApp>
 [-StandardQueryParams <PlaycustomappStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### MediaNoBody
```
Create-GPlaycustomappV1AccountsCustomApps [-Account] <Int64> [[-Alt] <AltEnum>] [-SourceFilePath] <String>
 -ContentType <String> [[-LanguageCode] <String>] [[-Title] <String>]
 [-StandardQueryParams <PlaycustomappStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### MediaWithBody
```
Create-GPlaycustomappV1AccountsCustomApps [-Account] <Int64> [[-Alt] <AltEnum>] [-SourceFilePath] <String>
 -ContentType <String> [-Body] <CustomApp> [-StandardQueryParams <PlaycustomappStandardQueryParameters>]
 [[-TargetUserEmail] <String>] [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
Create-GPlaycustomappV1AccountsCustomApps [-Account] <Int64> [[-LanguageCode] <String>] [[-Title] <String>]
 [-StandardQueryParams <PlaycustomappStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.Playcustomapp.v1 Index|gShell.Playcustomapp.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Create and publish a new custom app.  
<sub>[Back To Top](#topofpage) | [[gShell.Playcustomapp.v1 Index|gShell.Playcustomapp.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> Create-GPlaycustomappV1AccountsCustomApps -Account $SomeAccountLongObj -Body (New-GPlaycustomappCustomAppObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Create-GPlaycustomappV1AccountsCustomApps -Account $SomeAccountLongObj -SourceFilePath $SomeSourceFilePathStringObj -Body (New-GPlaycustomappCustomAppObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 3
```
PS C:\> Create-GPlaycustomappV1AccountsCustomApps -Account $SomeAccountLongObj
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 4
```
PS C:\> Create-GPlaycustomappV1AccountsCustomApps -Account $SomeAccountLongObj -SourceFilePath $SomeSourceFilePathStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.Playcustomapp.v1 Index|gShell.Playcustomapp.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -Account
Developer account ID.

Developer account ID.

```yaml
Type: Int64
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Alt
Description for object of type Google.Apis.Playcustomapp.v1.AccountsResource.CustomAppsResource.CreateMediaUpload.AltEnum is unavailable.

```yaml
Type: AltEnum
Parameter Sets: MediaNoBody, MediaWithBody
Aliases:
Accepted values: Json

Required: False
Position: 2
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Body
An object of type Google.Apis.Playcustomapp.v1.Data.CustomApp

```yaml
Type: CustomApp
Parameter Sets: WithBody, MediaWithBody
Aliases:

Required: True
Position: 3
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ContentType
The content type for this file

```yaml
Type: String
Parameter Sets: MediaNoBody, MediaWithBody
Aliases:

Required: True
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
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -LanguageCode
Default listing language in BCP 47 format.

```yaml
Type: String
Parameter Sets: MediaNoBody, NoBody
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -SourceFilePath
The path of the target file to upload, including filename and extension.

```yaml
Type: String
Parameter Sets: MediaNoBody, MediaWithBody
Aliases:

Required: True
Position: 6
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -StandardQueryParams
The standard query parameters for this Api, created with New-GPlaycustomappStandardQueryParameters or by creating a new object of type gShell.Playcustomapp.v1.PlaycustomappStandardQueryParameters

```yaml
Type: PlaycustomappStandardQueryParameters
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
Position: 7
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Title
Title for the Android app.

```yaml
Type: String
Parameter Sets: MediaNoBody, NoBody
Aliases:

Required: False
Position: 8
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
<sub>[Back To Top](#topofpage) | [[gShell.Playcustomapp.v1 Index|gShell.Playcustomapp.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### System.Int64
Developer account ID.

### System.Int64
Developer account ID.

### Google.Apis.Playcustomapp.v1.AccountsResource.CustomAppsResource.CreateMediaUpload.AltEnum
Description for object of type Google.Apis.Playcustomapp.v1.AccountsResource.CustomAppsResource.CreateMediaUpload.AltEnum is unavailable.

### Google.Apis.Playcustomapp.v1.Data.CustomApp
An object of type Google.Apis.Playcustomapp.v1.Data.CustomApp

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
Default listing language in BCP 47 format.

### System.String
The path of the target file to upload, including filename and extension.

### System.String
The email account to be targeted by the service account.

### System.String
Title for the Android app.  
<sub>[Back To Top](#topofpage) | [[gShell.Playcustomapp.v1 Index|gShell.Playcustomapp.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.Playcustomapp.v1 Index|gShell.Playcustomapp.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.Playcustomapp.v1 Index|gShell.Playcustomapp.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[]]

<sub>[Back To Top](#topofpage) | [[gShell.Playcustomapp.v1 Index|gShell.Playcustomapp.v1]] | [[API Modules Index|ModulesIndex]]</sub>



