The different ways Salesforce and the CMS interact (organized by management command):

# Partners
Partners are updated via the `update_partners` management command. It queries by field on the `Account` table, looking for RecordTypeId="012U0000000MeAuIAK".

# Partner Reviews
Partner reviews are updated via the `sync_reviews` management command. This command is responsible for syncing new reviews, changing the status of reviews - based on their review queue status in Salesforce, and removing reviews that have been deleted.

See [Salesforce: Partner Reviews](https://github.com/openstax/openstax-cms/wiki/Salesforce:-Partner-Reviews) for more information on how ratings and reviews work.

# Faculty Status (deprecated?)
# Opportunities
# Resource Downloads
# Savings Numbers
# Schools

