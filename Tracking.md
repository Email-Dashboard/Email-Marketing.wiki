# Sendgrid

# AWS SES

* Create a SNS  topic

* Add http subscriber `your-smart-mailing-host.tld/webhooks/sns`

* Create a Configuration Set https://docs.aws.amazon.com/ses/latest/DeveloperGuide/event-publishing-create-configuration-set.html

* Add SNS destination to created configuration set 

* Add this configuration set name to SMTP settings in Smart Emailing