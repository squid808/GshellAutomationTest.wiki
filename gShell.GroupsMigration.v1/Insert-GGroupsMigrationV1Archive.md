# <a name="topofpage"></a>Insert-GGroupsMigrationV1Archive
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Inserts a new mail into the archive of the Google group.  
<sub>[Back To Top](#topofpage) | [[gShell.GroupsMigration.v1 Index|gShell.GroupsMigration.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

### Default (Default)
```
Insert-GGroupsMigrationV1Archive [-GroupId] <String>
 [-StandardQueryParams <GroupsMigrationStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### Media
```
Insert-GGroupsMigrationV1Archive [-GroupId] <String> [[-Alt] <AltEnum>] [-SourceFilePath] <String>
 -ContentType <String> [-StandardQueryParams <GroupsMigrationStandardQueryParameters>]
 [[-TargetUserEmail] <String>] [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.GroupsMigration.v1 Index|gShell.GroupsMigration.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Inserts a new mail into the archive of the Google group.  
<sub>[Back To Top](#topofpage) | [[gShell.GroupsMigration.v1 Index|gShell.GroupsMigration.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> Insert-GGroupsMigrationV1Archive -GroupId $SomeGroupIdStringObj -SourceFilePath $SomeSourceFilePathStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Insert-GGroupsMigrationV1Archive -GroupId $SomeGroupIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.GroupsMigration.v1 Index|gShell.GroupsMigration.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -Alt
Description for object of type Google.Apis.GroupsMigration.v1.ArchiveResource.InsertMediaUpload.AltEnum is unavailable.

```yaml
Type: AltEnum
Parameter Sets: Media
Aliases:
Accepted values: Json

Required: False
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ContentType
The content type for this file

```yaml
Type: String
Parameter Sets: Media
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
Position: 1
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -GroupId
The group ID

The group ID

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 3
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -SourceFilePath
The path of the target file to upload, including filename and extension.

```yaml
Type: String
Parameter Sets: Media
Aliases:

Required: True
Position: 4
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -StandardQueryParams
The standard query parameters for this Api, created with New-GGroupsMigrationStandardQueryParameters or by creating a new object of type gShell.GroupsMigration.v1.GroupsMigrationStandardQueryParameters

```yaml
Type: GroupsMigrationStandardQueryParameters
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
Position: 5
Default value: None
Accept pipeline input: False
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
<sub>[Back To Top](#topofpage) | [[gShell.GroupsMigration.v1 Index|gShell.GroupsMigration.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### Google.Apis.GroupsMigration.v1.ArchiveResource.InsertMediaUpload.AltEnum
Description for object of type Google.Apis.GroupsMigration.v1.ArchiveResource.InsertMediaUpload.AltEnum is unavailable.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
The group ID

### System.String
The group ID

### System.String
The path of the target file to upload, including filename and extension.

### System.String
The email account to be targeted by the service account.  
<sub>[Back To Top](#topofpage) | [[gShell.GroupsMigration.v1 Index|gShell.GroupsMigration.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.GroupsMigration.v1 Index|gShell.GroupsMigration.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.GroupsMigration.v1 Index|gShell.GroupsMigration.v1]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[]]

<sub>[Back To Top](#topofpage) | [[gShell.GroupsMigration.v1 Index|gShell.GroupsMigration.v1]] | [[API Modules Index|ModulesIndex]]</sub>



