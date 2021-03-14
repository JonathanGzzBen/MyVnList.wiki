This page will document models used by the project.

# Model Guidelines
* Properties will have five columns: Property, Flag, Type, null?, Description.
* Property names are written in PascalCase.
* Type is specified using built-in C# types.


# VisualNovel

| Property         |   Type   | null? | Description                                                  |
| :--------------- | :------: | :---: | :----------------------------------------------------------- |
| Id               | integer  |  no   | VisualNovel ID                                               |
| Title            |  string  |  no   | Main title                                                   |
| OriginalTitle    |  string  |  yes  | Original/official title                                      |
| ReleaseDate      |   date   |  yes  | Date of the first release                                    |
| Languages        | string[] |  no   | Available languages                                          |
| OriginalLanguage |  string  |  no   | Original language                                            |
| Platforms        | string[] |  yes  | Can be an null when unknown or nothing has been released yet |
| Aliases          | string[] |  yes  | Alternatives titles                                          |
| Length           | integer  |  yes  | Length of the game in hours                                  |
| Description      |  string  |  yes  | Description of the VN                                        |
| Links            | string[] |  yes  | Links related to VN such as wikis                            |
| ImageUrl         |  string  |  yes  | Link to VN image                                             |
