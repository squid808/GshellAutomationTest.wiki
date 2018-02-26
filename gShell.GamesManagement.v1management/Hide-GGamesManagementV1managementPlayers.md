# Hide-GGamesManagementV1managementPlayers

## SYNOPSIS
Hide the given player's leaderboard scores from the given application.

## SYNTAX

```
Hide-GGamesManagementV1managementPlayers [-ApplicationId] <String> [-PlayerId] <String>
 [-StandardQueryParams <GamesManagementStandardQueryParameters>] [[-TargetUserEmail] <String>]
 [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Hide the given player's leaderboard scores from the given application.
This method is only available to user accounts for your developer console.

## EXAMPLES

### EXAMPLE 1
```
PS C:\> Hide-GGamesManagementV1managementPlayers -ApplicationId $SomeApplicationIdStringObj -PlayerId $SomePlayerIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

## PARAMETERS

### -ApplicationId
The application ID from the Google Play developer console.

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

### -PlayerId
A player ID.
A value of me may be used in place of the authenticated player's ID.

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
The standard query parameters for this Api, created with New-GGamesManagementStandardQueryParameters or by creating a new object of type gShell.GamesManagement.v1management.GamesManagementStandardQueryParameters

```yaml
Type: GamesManagementStandardQueryParameters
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
The application ID from the Google Play developer console.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.String
A player ID.
A value of me may be used in place of the authenticated player's ID.

### System.String
The email account to be targeted by the service account.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

