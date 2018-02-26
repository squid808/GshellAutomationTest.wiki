# Get-GSurveysV2Results

## SYNOPSIS
Retrieves any survey results that have been produced so far.

## SYNTAX

### Default (Default)
```
Get-GSurveysV2Results [-SurveyUrlId] <String> [-StandardQueryParams <SurveysStandardQueryParameters>]
 [[-TargetUserEmail] <String>] [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

### Media
```
Get-GSurveysV2Results [-SurveyUrlId] <String> [-DownloadPath] <String>
 [-StandardQueryParams <SurveysStandardQueryParameters>] [[-TargetUserEmail] <String>] [[-GAuthId] <String>]
 [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Retrieves any survey results that have been produced so far.
Results are formatted as an Excel file.
You must add '?alt=media' to the URL as an argument to get results.

## EXAMPLES

### EXAMPLE 1
```
PS C:\> Get-GSurveysV2Results -SurveyUrlId $SomeSurveyUrlIdStringObj -DownloadPath $SomeDownloadPathStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

### EXAMPLE 2
```
PS C:\> Get-GSurveysV2Results -SurveyUrlId $SomeSurveyUrlIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

## PARAMETERS

### -DownloadPath
The target download path of the file, including filename and extension.

```yaml
Type: String
Parameter Sets: Media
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

### -StandardQueryParams
The standard query parameters for this Api, created with New-GSurveysStandardQueryParameters or by creating a new object of type gShell.Surveys.v2.SurveysStandardQueryParameters

```yaml
Type: SurveysStandardQueryParameters
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -SurveyUrlId
External URL ID for the survey.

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
The target download path of the file, including filename and extension.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
External URL ID for the survey.

### System.String
The email account to be targeted by the service account.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

