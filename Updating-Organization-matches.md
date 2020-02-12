# Preparations
For testing purposes, I prepared a specific set of data to upload.
For every provider, one organization was uploaded, with the same name: "HOUSING AUTHORITY OF THE COUNTY OF Commoncounty (ABCD)".

# The effect
The approach allowed to create 30 Organization Matches (every organization to every organization) - available for admin user in entity with the same name.

Info available from this entity include:
* ID of the organization match
* Timestamp of creating the match
* Info if the match is dismissed
* Dismiss comment
* Dismiss date
* Dismissed by
* Organization record
* Partner Version

By default, Dismissed should be false and information about it should be empty. The content of those fields is updated after performing Dismiss activity on multi/all records view.

# Unmatching
I achieved exemplary unmatching by changing the name in LAAC provider data from "HOUSING AUTHORITY OF THE COUNTY OF Commoncounty (ABCD)" to "Hospital for children".
Now there are available 20 Organization matches and matches for mentioned organization provided by LAAC are lost and no longer available.

# Rematching
By uploading LAAC data with the Organization's name changed back to "HOUSING AUTHORITY OF THE COUNTY OF Commoncounty (ABCD)", I achieved rematching this Organization back to all of the Organizations with the same name.
Differences that occur here are simple: since it's a new match, the ID and date of the match is also new. Dismiss information is empty by default.

# Remarks
In the ServiceNet, it is possible to hide Organizations on the UI when the user doesn't want or need to see them anymore. 
This feature is available from the homepage as well as from multi/all record view by clicking "x" in the upper right of a match with the tooltip "Done with this record".
Since this feature has no impact on Organization Match, **information about hidden Organizations is not displayed in Organization Matches entity**. A list of hidden Organizations is available from the upper user panel, "View Hidden Records" on username dropdown.

# Data
Data used for documenting Organization Matches behavior is available in private reposition:
https://github.com/benetech/ServiceNetData/tree/master/OneRecord