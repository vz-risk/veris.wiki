This section describes the information assets that were compromised during the incident. “Compromised” refers to any loss of confidentiality/possession, integrity/authenticity, availability/utility (primary security attributes). Naturally, an incident can involve multiple assets and affect multiple attributes of those assets.

The assets which were affected in the incident are modeled in an array called assets. Each item in the array is an object consisting of a variety variable and optionally a number of that asset variety which was affected. Other variables in this field record the ownership and management of the assets and whether or not cloud hosting was a factor in the incident.

# Asset.assets
The list of affected organizational assets is called 'assets' and is represented as an array of items in the 'asset' root field. Just remember that the incident has one asset object and within that object is a list of affected assets. Each item in the list must have one variety and may also have an amount listed.

## Asset.assets.x.variety
blah
## Asset.assets.x.amount
blah

# Asset.cloud

# Asset.country

# Asset.governance