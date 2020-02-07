# Preparations
For testing purposes, I prepared a specific set of data to upload.
For every provider, one organization was uploaded, with the same name: HOUSING AUTHORITY OF THE COUNTY OF Commoncounty (ABCD).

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
