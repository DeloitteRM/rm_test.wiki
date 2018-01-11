#Files that are ignored in GIT until stated otherwise

##BR Switch off (until 15th April)

1. Deactivate workflows "BR Set Record Type of Business Plan to BR01" and "BR Set Record Type of Business Plan to BR02"

2. Activate workflow "Business Plan BR Non transactional" and "Business Plan BR Transactional"

##USA Cornerstone Integration (until is not clear yet)

* Account object

* AccountTriggerHandler (Code comment)

1. Line no.128 (createOutboundqueueRecordsForAccountInsert)
2. Line no.141 (createOutboundqueueRecordsForAccountUpdate)
3. Line no.186 (CreateObqOnAccMergeDelete)
4. Line no.187 (createOutboundqueueRecordsForAccountDelete)

* ContactTriggerHandler (Code comment)

1. Line no.58 (createOutboundqueueRecordsForContactInsert)
2. Line no.79 (createOutboundqueueRecordsForContactUpdate)