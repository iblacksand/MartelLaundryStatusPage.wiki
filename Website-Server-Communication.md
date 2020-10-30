# Website-Server Communication

## Communication Codes

| Shortcode | Description                                                                                                                                           |
|-----------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| `amUser`  | Denotes the socket corresponds to a user on the website. Used as a "hello". Initialize the user with starting information. Sent from client to server |
| `updateClient`  | Updates all of the clients with the new information. Packet is JSON with information to fill the tables on client-side                                |

## JSON Format

*This is a placeholder*

```json
{
    "glossary": {
        "title": "example glossary",
		"GlossDiv": {
            "title": "S",
			"GlossList": {
                "GlossEntry": {
                    "ID": "SGML",
					"SortAs": "SGML",
					"GlossTerm": "Standard Generalized Markup Language",
					"Acronym": "SGML",
					"Abbrev": "ISO 8879:1986",
					"GlossDef": {
                        "para": "A meta-markup language, used to create markup languages such as DocBook.",
						"GlossSeeAlso": ["GML", "XML"]
                    },
					"GlossSee": "markup"
                }
            }
        }
    }
}
```