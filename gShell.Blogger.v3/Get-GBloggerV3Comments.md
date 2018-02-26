# Get-GBloggerV3Comments

## SYNOPSIS
Gets one comment by ID.

## SYNTAX

```
Get-GBloggerV3Comments [-BlogId] <String> [-PostId] <String> [-CommentId] <String> [[-View] <ViewEnum>]
 [-StandardQueryParams <BloggerStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Gets one comment by ID.

## EXAMPLES

### EXAMPLE 1
```
PS C:\> Get-GBloggerV3Comments -BlogId $SomeBlogIdStringObj -PostId $SomePostIdStringObj -CommentId $SomeCommentIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

## PARAMETERS

### -BlogId
ID of the blog to containing the comment.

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

### -CommentId
The ID of the comment to get.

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

### -PostId
ID of the post to fetch posts from.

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
Access level for the requested comment (default: READER).
Note that some comments will require elevated permissions, for example comments where the parent posts which is in a draft state, or comments that are pending moderation.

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
ID of the blog to containing the comment.

### System.String
The ID of the comment to get.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
ID of the post to fetch posts from.

### System.String
The email account to be targeted by the service account.

### Google.Apis.Blogger.v3.CommentsResource.GetRequest.ViewEnum
Access level for the requested comment (default: READER).
Note that some comments will require elevated permissions, for example comments where the parent posts which is in a draft state, or comments that are pending moderation.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

