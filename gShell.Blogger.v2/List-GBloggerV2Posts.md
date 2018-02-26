# <a name="topofpage"></a>List-GBloggerV2Posts
[Synopsis](#synopsis) | [Syntax](#syntax) | [Description](#description) | [Examples](#examples) | [Parameters](#parameters) | [Inputs](#inputs) | [Outputs](#outputs) | [Notes](#notes) | [Related Links](#related-links)

## SYNOPSIS
Retrieves a list of posts, possibly filtered.  
<sub>[Back To Top](#topofpage) | [[gShell.Blogger.v2 Index|gShell.Blogger.v2]] | [[API Modules Index|ModulesIndex]]</sub>


## SYNTAX

```
List-GBloggerV2Posts [-BlogId] <String> [[-FetchBodies] <Boolean>] [[-MaxResults] <Int64>]
 [[-StartDate] <DateTime>] [-StandardQueryParams <BloggerStandardQueryParameters>]
 [[-TargetUserEmail] <String>] [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```  
<sub>[Back To Top](#topofpage) | [[gShell.Blogger.v2 Index|gShell.Blogger.v2]] | [[API Modules Index|ModulesIndex]]</sub>


## DESCRIPTION
Retrieves a list of posts, possibly filtered.  
<sub>[Back To Top](#topofpage) | [[gShell.Blogger.v2 Index|gShell.Blogger.v2]] | [[API Modules Index|ModulesIndex]]</sub>


## EXAMPLES

### EXAMPLE 1
```
PS C:\> List-GBloggerV2Posts -BlogId $SomeBlogIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.  
<sub>[Back To Top](#topofpage) | [[gShell.Blogger.v2 Index|gShell.Blogger.v2]] | [[API Modules Index|ModulesIndex]]</sub>


## PARAMETERS

### -BlogId
ID of the blog to fetch posts from.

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

### -FetchBodies
Whether the body content of posts is included.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 1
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
Position: 2
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -MaxResults
Maximum number of posts to fetch.

```yaml
Type: Int64
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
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

### -StartDate
Earliest post date to fetch, a date-time with RFC 3339 formatting.

```yaml
Type: DateTime
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: True (ByPropertyName)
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
<sub>[Back To Top](#topofpage) | [[gShell.Blogger.v2 Index|gShell.Blogger.v2]] | [[API Modules Index|ModulesIndex]]</sub>


## INPUTS

### System.String
ID of the blog to fetch posts from.

### System.Boolean
Whether the body content of posts is included.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.Int64
Maximum number of posts to fetch.

### System.DateTime
Earliest post date to fetch, a date-time with RFC 3339 formatting.

### System.String
The email account to be targeted by the service account.  
<sub>[Back To Top](#topofpage) | [[gShell.Blogger.v2 Index|gShell.Blogger.v2]] | [[API Modules Index|ModulesIndex]]</sub>


## OUTPUTS  
<sub>[Back To Top](#topofpage) | [[gShell.Blogger.v2 Index|gShell.Blogger.v2]] | [[API Modules Index|ModulesIndex]]</sub>


## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.  
<sub>[Back To Top](#topofpage) | [[gShell.Blogger.v2 Index|gShell.Blogger.v2]] | [[API Modules Index|ModulesIndex]]</sub>


## RELATED LINKS

[[Get-GBloggerV2Posts]]

<sub>[Back To Top](#topofpage) | [[gShell.Blogger.v2 Index|gShell.Blogger.v2]] | [[API Modules Index|ModulesIndex]]</sub>



