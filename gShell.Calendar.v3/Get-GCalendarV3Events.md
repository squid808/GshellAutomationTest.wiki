# Get-GCalendarV3Events

## SYNOPSIS
Returns an event.

## SYNTAX

```
Get-GCalendarV3Events [-CalendarId] <String> [-EventId] <String> [[-AlwaysIncludeEmail] <Boolean>]
 [[-MaxAttendees] <Int32>] [[-TimeZone] <String>] [-StandardQueryParams <CalendarStandardQueryParameters>]
 [[-TargetUserEmail] <String>] [[-GAuthId] <String>] [-WhatIf] [-Confirm] [<CommonParameters>]
```

## DESCRIPTION
Returns an event.

## EXAMPLES

### EXAMPLE 1
```
PS C:\> Get-GCalendarV3Events -CalendarId $SomeCalendarIdStringObj -EventId $SomeEventIdStringObj
```

This automatically generated example shows a minimal way to call this cmdlet.

## PARAMETERS

### -AlwaysIncludeEmail
Whether to always include a value in the email field for the organizer, creator and attendees, even if no real email is available (i.e.
a generated, non-working value will be provided).
The use of this option is discouraged and should only be used by clients which cannot handle the absence of an email address value in the mentioned places.
Optional.
The default is False.

```yaml
Type: Boolean
Parameter Sets: (All)
Aliases:

Required: False
Position: 0
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -CalendarId
Calendar identifier.
To retrieve calendar IDs call the calendarList.list method.
If you want to access the primary calendar of the currently logged in user, use the 'primary' keyword.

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

### -EventId
Event identifier.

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

### -GAuthId
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 3
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -MaxAttendees
The maximum number of attendees to include in the response.
If there are more than the specified number of attendees, only the participant is returned.
Optional.

```yaml
Type: Int32
Parameter Sets: (All)
Aliases:

Required: False
Position: 4
Default value: None
Accept pipeline input: True (ByPropertyName)
Accept wildcard characters: False
```

### -StandardQueryParams
The standard query parameters for this Api, created with New-GCalendarStandardQueryParameters or by creating a new object of type gShell.Calendar.v3.CalendarStandardQueryParameters

```yaml
Type: CalendarStandardQueryParameters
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

### -TimeZone
Time zone used in the response.
Optional.
The default is the time zone of the calendar.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: 6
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

### System.Boolean
Whether to always include a value in the email field for the organizer, creator and attendees, even if no real email is available (i.e.
a generated, non-working value will be provided).
The use of this option is discouraged and should only be used by clients which cannot handle the absence of an email address value in the mentioned places.
Optional.
The default is False.

### System.String
Calendar identifier.
To retrieve calendar IDs call the calendarList.list method.
If you want to access the primary calendar of the currently logged in user, use the 'primary' keyword.

### System.String
Event identifier.

### System.String
The GAuthId representing the gShell auth credentials this cmdlet should use to run.

### System.Int32
The maximum number of attendees to include in the response.
If there are more than the specified number of attendees, only the participant is returned.
Optional.

### System.String
The email account to be targeted by the service account.

### System.String
Time zone used in the response.
Optional.
The default is the time zone of the calendar.

## OUTPUTS

## NOTES
Part of the gShell Project, relating to the Google Directory API; see Related Links or use the -Online parameter.

## RELATED LINKS

[[Getting started with gShell]](https://github.com/squid808/gShell/wiki/Getting-Started)

