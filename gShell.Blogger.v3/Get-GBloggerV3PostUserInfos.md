# Get-GBloggerV3PostUserInfos

## SYNOPSIS
Gets one post and user info pair, by post ID and user ID.

## SYNTAX

```
Get-GBloggerV3PostUserInfos [-UserId] <String> [-BlogId] <String> [-PostId] <String> [[-MaxComments] <Int64>]
 [-StandardQueryParams <BloggerStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Gets one post and user info pair, by post ID and user ID.
The post user info contains per-user information about the post, such as access rights, specific to the user.

## EXAMPLES

### EXAMPLE 1
```
PS C:\> Get-GBloggerV3PostUserInfos -UserId $SomeUserIdStringObj -BlogId $SomeBlogIdStringObj -PostId $SomePostIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

## PARAMETERS

### -BlogId
The ID of the blog.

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

### -PostId
The ID of the post to get.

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

### -UserId
ID of the user for the per-user information to be fetched.
Either the word 'self' (sans quote marks) or the user's profile identifier.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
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
The ID of the blog.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.Int64
Maximum number of comments to pull back on a post.

### System.String
The ID of the post to get.

### System.String
The email account to be targeted by the service account.

### System.String
ID of the user for the per-user information to be fetched.
Either the word 'self' (sans quote marks) or the user's profile identifier.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

