# <a name="topofpage"></a>List-GAdSenseV1_4AccountsCustomchannelsAdunits
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
List all ad units in the specified custom channel.  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

```
List-GAdSenseV1_4AccountsCustomchannelsAdunits [-AccountId] <String> [-AdClientId] <String>
 [-CustomChannelId] <String> [[-IncludeInactive] <Boolean>] [[-MaxResults] <Int32>]
 [-StandardQueryParams <AdSenseStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
List all ad units in the specified custom channel.  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> List-GAdSenseV1_4AccountsCustomchannelsAdunits -AccountId $SomeAccountIdStringObj -AdClientId $SomeAdClientIdStringObj -CustomChannelId $SomeCustomChannelIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -AccountId
Account to which the ad client belongs.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -AdClientId
Ad client which contains the custom channel.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -CustomChannelId
Custom channel for which to list ad units.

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

### -GAuthId
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -IncludeInactive
Whether to include inactive ad units.
Default: true.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -MaxResults
The maximum number of ad units to include in the response, used for paging.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 5
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -StandardQueryParams
The standard query parameters for this Api, created with New-GAdSenseStandardQueryParameters or by creating a new object of type gShell.AdSense.v1_4.AdSenseStandardQueryParameters

```yaml
Type: AdSenseStandardQueryParameters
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
Position: 6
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
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### System.String
Account to which the ad client belongs.

### System.String
Ad client which contains the custom channel.

### System.String
Custom channel for which to list ad units.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.Boolean
Whether to include inactive ad units.
Default: true.

### System.Int32
The maximum number of ad units to include in the response, used for paging.

### System.String
The email account to be targeted by the service account.  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[]]

<sub>[Back To Top](#topofpage) | [[gShell.AdSense.v1_4 Index|gShell.AdSense.v1_4]] | [[API Modules Index|ModulesIndex]]</sub>



