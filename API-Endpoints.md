# Authentication

All API endpoints expect a HTTP header in the form:

    Authorization: Token abc123

where `abc123` is the secret token of an API key in the database.

# Endpoints

## Find Pairing

**GET**

**/api/find_pairing/?player={username}**

**/api/find_pairing/?white={username}&black={username}**

**/api/find_pairing/?season={season_id}&player={username}**

**/api/find_pairing/?season={season_id}&white={username}&black={username}**

Finds the pairing for the latest round corresponding to the given player(s) and season (the current season if not specified). If a pairing is not found with the specified colors it will look for a pairing with opposite colors.

Result format:

    {
        "pairing": {
            "season_id": 4,
            "white_team": "The Little Forkers",
            "white_team_number": 10
            "black_team": "Knife f5",
            "black_team_number": 5,
            "white": "brianmcdonald",
            "white_rating": 2076,
            "black": "cyanfish",
            "black_rating": 2159,
            "game_link": "http://en.lichess.org/FVDwoKeI",
            "result": "0-1",
            "datetime": "2016-07-21T22:00:00Z"
    }

Error format:

    {
        "pairing": null,
        "error": "not_found"
    }

Possible errors: `no_data`, `not_found`, `ambiguous`

## Update Pairing

**POST**

**/api/update_pairing/**

Updates the pairing for the latest round corresponding to the given player(s) and season.

Form data parameters:

    # Query parameters
    season={season_id}
    white={username}
    black={username}

    # Update parameters
    game_link={url}
    result={result_str}

All parameters are optional. Unrecognized parameters are ignored.

Result format:

    {
        "updated": 1
    }

Error format:

    {
        "updated": 0,
        "error": "not_found"
    }

Possible errors: `no_data`, `not_found`, `ambiguous`

## Get Roster

**GET**

**/api/get_roster/?league={league_tag}**

**/api/get_roster/?season={season_id}**

Gets the rosters for the specified season or the current season of the specified league. Alternates are sorted by their priority (highest first).

Result format:

    {
        "season_id": 4,
        "players": [{
            "username": "cyanfish",
            "rating": 2159
        }, ...],
        "teams": [{
            "name": "Knights who say 'Nf3'",
            "number": 1,
            "players": [{
                 "username": "Atrophied",
                 "is_captain": false,
                 "board_number": 1
            }, ...]
        }, ...]
        "alternates": [{
            "board_number": 1,
            "usernames": ["Kobol", ...]
        }, ...]

Error format:

    {
        "season_id": null,
        "players": null,
        "teams": null,
        "error": "no_data"
    }

Possible errors: `no_data`

## Assign Alternate

**POST**

**/api/assign_alternate/**

Assigns an alternate for the given round. Only designated alternates for the given board (or team members playing up) are allowed as alternates.

Form data parameters:

    season={season_id}
    round={round_num}
    team={team_num}
    board={board_num}
    player={player_name}

All parameters except `season` are mandatory.

Result format:

    {
        "updated": 1
    }

Error format:

    {
        "updated": 0,
        "error": "not_an_alternate"
    }

Possible errors: `no_data`, `player_not_found`, `round_over`, `not_an_alternate`

## Set Availability

**POST**

**/api/set_availability/**

Sets availability for the given player and round.

Form data parameters:

    season={season_id}
    round={round_num}
    player={player_name}
    available={true|false}

All parameters except `season` are mandatory.

Result format:

    {
        "updated": 1
    }

Error format:

    {
        "updated": 0,
        "error": "round_over"
    }

Possible errors: `no_data`, `player_not_found`, `round_over`

## League Document

**GET**

**/api/league_document/?league={league_tag}&type={document_type}&strip_html={true|false}**

Gets the league document of the given type.

Result format:

    {
        "name": "{document_name}",
        "content": "{document_content}"
    }

Error format:

    {
        "name": null,
        "content": null,
        "error": "not_found"
    }

Possible errors: `not_found`
