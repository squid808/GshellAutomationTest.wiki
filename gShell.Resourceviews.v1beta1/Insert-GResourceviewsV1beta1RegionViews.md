# <a name="topofpage"></a>Insert-GResourceviewsV1beta1RegionViews
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Create a resource view.  
<sub>[Back To Top](#topofpage) | [[gShell.Resourceviews.v1beta1 Index|gShell.Resourceviews.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

### WithBody (Default)
```
Insert-GResourceviewsV1beta1RegionViews [-ProjectName] <String> [-Region] <String> [-Body] <ResourceView>
 [-StandardQueryParams <ResourceviewsStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### NoBody
```
Insert-GResourceviewsV1beta1RegionViews [-ProjectName] <String> [-Region] <String> [-CreationTime <String>]
 [-Description <String>] [-Id <String>] [-Kind <String>]
 [-Labels <System.Collections.Generic.IList`1[Google.Apis.Resourceviews.v1beta1.Data.Label]>]
 [-LastModified <String>] [-Members <System.Collections.Generic.IList`1[System.String]>] [-Name <String>]
 [-NumMembers <Int64>] [-SelfLink <String>] [-StandardQueryParams <ResourceviewsStandardQueryParameters>]
 [[-TargetUserEmail] <String>] [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.Resourceviews.v1beta1 Index|gShell.Resourceviews.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Create a resource view.  
<sub>[Back To Top](#topofpage) | [[gShell.Resourceviews.v1beta1 Index|gShell.Resourceviews.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> Insert-GResourceviewsV1beta1RegionViews -ProjectName $SomeProjectNameStringObj -Region $SomeRegionStringObj -Body (New-GResourceviewsResourceViewObj...)
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Insert-GResourceviewsV1beta1RegionViews -ProjectName $SomeProjectNameStringObj -Region $SomeRegionStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.Resourceviews.v1beta1 Index|gShell.Resourceviews.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -Body
An object of type Google.Apis.Resourceviews.v1beta1.Data.ResourceView

```yaml
Type: ResourceView
Parameter Sets: WithBody
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -CreationTime
The creation time of the resource view.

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

### -Description
The detailed description of the resource view.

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
\[Output Only\] The ID of the resource view.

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

### -Kind
Type of the resource.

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

### -Labels
The labels for events.

```yaml
Type: System.Collections.Generic.IList`1[Google.Apis.Resourceviews.v1beta1.Data.Label]
Parameter Sets: NoBody
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -LastModified
The last modified time of the view.
Not supported yet.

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

### -Members
A list of all resources in the resource view.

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

### -Name
The name of the resource view.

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

### -NumMembers
The total number of resources in the resource view.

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

### -SelfLink
\[Output Only\] A self-link to the resource view.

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
Position: 4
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

### Google.Apis.Resourceviews.v1beta1.Data.ResourceView
An object of type Google.Apis.Resourceviews.v1beta1.Data.ResourceView

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
The project name of the resource view.

### System.String
The region name of the resource view.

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
[[List-GResourceviewsV1beta1RegionViews]]  
[[Listresources-GResourceviewsV1beta1RegionViews]]  
[[Removeresources-GResourceviewsV1beta1RegionViews]]

<sub>[Back To Top](#topofpage) | [[gShell.Resourceviews.v1beta1 Index|gShell.Resourceviews.v1beta1]] | [[API Modules Index|ModulesIndex]]</sub>



