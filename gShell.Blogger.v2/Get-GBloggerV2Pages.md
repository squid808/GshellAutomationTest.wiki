# <a name="topofpage"></a>Get-GBloggerV2Pages
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Gets one blog page by id.  
<sub>[Back To Top](#topofpage) | [[gShell.Blogger.v2 Index|gShell.Blogger.v2]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

```
Get-GBloggerV2Pages [-BlogId] <String> [-PageId] <String>
 [-StandardQueryParams <BloggerStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.Blogger.v2 Index|gShell.Blogger.v2]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Gets one blog page by id.  
<sub>[Back To Top](#topofpage) | [[gShell.Blogger.v2 Index|gShell.Blogger.v2]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> Get-GBloggerV2Pages -BlogId $SomeBlogIdStringObj -PageId $SomePageIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.Blogger.v2 Index|gShell.Blogger.v2]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -BlogId
ID of the blog containing the page.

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

### -PageId
The ID of the page to get.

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
The standard query parameters for this Api, created with New-GBloggerStandardQueryParameters or by creating a new object of type gShell.Blogger.v2.BloggerStandardQueryParameters

```yaml
Type: BloggerStandardQueryParameters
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
<sub>[Back To Top](#topofpage) | [[gShell.Blogger.v2 Index|gShell.Blogger.v2]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### System.String
ID of the blog containing the page.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
The ID of the page to get.

### System.String
The email account to be targeted by the service account.  
<sub>[Back To Top](#topofpage) | [[gShell.Blogger.v2 Index|gShell.Blogger.v2]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.Blogger.v2 Index|gShell.Blogger.v2]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.Blogger.v2 Index|gShell.Blogger.v2]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[List-GBloggerV2Pages]]

<sub>[Back To Top](#topofpage) | [[gShell.Blogger.v2 Index|gShell.Blogger.v2]] | [[API Modules Index|ModulesIndex]]</sub>



