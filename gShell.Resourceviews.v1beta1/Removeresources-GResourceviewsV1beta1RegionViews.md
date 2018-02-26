# <a name="topofpage"></a>Removeresources-GResourceviewsV1beta1RegionViews
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Remove resources from the view.  
<sub>[Back To Top](#topofpage) | [[gShell.Resourceviews.v1beta1 Index|gShell.Resourceviews.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

### WithBody (Default)
```
Removeresources-GResourceviewsV1beta1RegionViews [-ProjectName] <String> [-Region] <String>
 [-ResourceViewName] <String> [-Body] <RegionViewsRemoveResourcesRequest>
 [-StandardQueryParams <ResourceviewsStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
Removeresources-GResourceviewsV1beta1RegionViews [-ProjectName] <String> [-Region] <String>
 [-ResourceViewName] <String> [-Resources <System.Collections.Generic.IList`1[System.String]>]
 [-StandardQueryParams <ResourceviewsStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.Resourceviews.v1beta1 Index|gShell.Resourceviews.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Remove resources from the view.  
<sub>[Back To Top](#topofpage) | [[gShell.Resourceviews.v1beta1 Index|gShell.Resourceviews.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> Removeresources-GResourceviewsV1beta1RegionViews -ProjectName $SomeProjectNameStringObj -Region $SomeRegionStringObj -ResourceViewName $SomeResourceViewNameStringObj -Body (New-GResourceviewsRegionViewsRemoveResourcesRequestObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Removeresources-GResourceviewsV1beta1RegionViews -ProjectName $SomeProjectNameStringObj -Region $SomeRegionStringObj -ResourceViewName $SomeResourceViewNameStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.Resourceviews.v1beta1 Index|gShell.Resourceviews.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -Body
An object of type Google.Apis.Resourceviews.v1beta1.Data.RegionViewsRemoveResourcesRequest

```yaml
Type: RegionViewsRemoveResourcesRequest
Parameter Sets: WithBody
Aliases:

Required: True
Position: 0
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

### -ProjectName
The project name of the resource view.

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

### -Region
The region name of the resource view.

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

### -Resources
The list of resources to be removed.

```yaml
Type: System.Collections.Generic.IList`1[System.String]
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ResourceViewName
The name of the resource view.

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

### -StandardQueryParams
The standard query parameters for this Api, created with New-GResourceviewsStandardQueryParameters or by creating a new object of type gShell.Resourceviews.v1beta1.ResourceviewsStandardQueryParameters

```yaml
Type: ResourceviewsStandardQueryParameters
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
<sub>[Back To Top](#topofpage) | [[gShell.Resourceviews.v1beta1 Index|gShell.Resourceviews.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### Google.Apis.Resourceviews.v1beta1.Data.RegionViewsRemoveResourcesRequest
An object of type Google.Apis.Resourceviews.v1beta1.Data.RegionViewsRemoveResourcesRequest

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
The project name of the resource view.

### System.String
The region name of the resource view.

### System.String
The name of the resource view.

### System.String
The email account to be targeted by the service account.  
<sub>[Back To Top](#topofpage) | [[gShell.Resourceviews.v1beta1 Index|gShell.Resourceviews.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.Resourceviews.v1beta1 Index|gShell.Resourceviews.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.Resourceviews.v1beta1 Index|gShell.Resourceviews.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[Addresources-GResourceviewsV1beta1RegionViews]]  
[[Delete-GResourceviewsV1beta1RegionViews]]  
[[Get-GResourceviewsV1beta1RegionViews]]  
[[Insert-GResourceviewsV1beta1RegionViews]]  
[[List-GResourceviewsV1beta1RegionViews]]  
[[Listresources-GResourceviewsV1beta1RegionViews]]

<sub>[Back To Top](#topofpage) | [[gShell.Resourceviews.v1beta1 Index|gShell.Resourceviews.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>



