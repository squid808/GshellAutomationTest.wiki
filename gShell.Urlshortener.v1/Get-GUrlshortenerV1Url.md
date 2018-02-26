# Get-GUrlshortenerV1Url

## SYNOPSIS
Expands a short URL or gets creation time and analytics.

## SYNTAX

```
Get-GUrlshortenerV1Url [-ShortUrl] <String> [[-Projection] <ProjectionEnum>]
 [-StandardQueryParams <UrlshortenerStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Expands a short URL or gets creation time and analytics.

## EXAMPLES

### EXAMPLE 1
```
PS C:\> Get-GUrlshortenerV1Url -ShortUrl $SomeShortUrlStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

## PARAMETERS

### -GAuthId
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 0
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Projection
Additional information to return.

```yaml
Type: ProjectionEnum
Parameter Sets: (All)
Aliases:
Accepted values: ANALYTICSCLICKS, ANALYTICSTOPSTRINGS, FULL

Required: False
Position: 1
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -ShortUrl
The short URL, including the protocol.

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
The standard query parameters for this Api, created with New-GUrlshortenerStandardQueryParameters or by creating a new object of type gShell.Urlshortener.v1.UrlshortenerStandardQueryParameters

```yaml
Type: UrlshortenerStandardQueryParameters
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

## INPUTS

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### Google.Apis.Urlshortener.v1.UrlResource.GetRequest.ProjectionEnum
Additional information to return.

### System.String
The short URL, including the protocol.

### System.String
The email account to be targeted by the service account.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

