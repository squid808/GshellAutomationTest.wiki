# GetByPath-GBloggerV3Posts

## SYNOPSIS
Retrieve a Post by Path.

## SYNTAX

```
GetByPath-GBloggerV3Posts [-BlogId] <String> [-Path] <String> [[-MaxComments] <Int64>] [[-View] <ViewEnum>]
 [-StandardQueryParams <BloggerStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Retrieve a Post by Path.

## EXAMPLES

### EXAMPLE 1
```
PS C:\> GetByPath-GBloggerV3Posts -BlogId $SomeBlogIdStringObj -Path $SomePathStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

## PARAMETERS

### -BlogId
ID of the blog to fetch the post from.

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

### -MaxComments
Maximum number of comments to pull back on a post.

```yaml
Type: Int64
Parameter Sets: (All)
Aliases:

Required: False
Position: 2
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -Path
Path of the Post to retrieve.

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

### -StandardQueryParams
The standard query parameters for this Api, created with New-GBloggerStandardQueryParameters or by creating a new object of type gShell.Blogger.v3.BloggerStandardQueryParameters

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
Position: 4
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -View
Access level with which to view the returned result.
Note that some fields require elevated access.

```yaml
Type: ViewEnum
Parameter Sets: (All)
Aliases:
Accepted values: ADMIN, AUTHOR, READER

Required: False
Position: 5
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

### System.String
ID of the blog to fetch the post from.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.Int64
Maximum number of comments to pull back on a post.

### System.String
Path of the Post to retrieve.

### System.String
The email account to be targeted by the service account.

### Google.Apis.Blogger.v3.PostsResource.GetByPathRequest.ViewEnum
Access level with which to view the returned result.
Note that some fields require elevated access.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

