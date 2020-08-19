The `office365_api` module makes use of the `O365` package.

# Azure App Registration

An Azure App has to be registered for the sending domain in
order for Postage to send emails on its behalf. This guidance
has been largely adapted from the [O365 package](https://pypi.org/project/O365/#mailbox)
page and should assist with the registration process.

1. As an administrative user, using your domain credentials
at Microsoft's [Admin Portal](https://admin.microsoft.com/AdminPortal/Home).
2. Visit this URL to access [RegisteredApps](https://portal.azure.com/#blade/Microsoft_AAD_IAM/ActiveDirectoryMenuBlade/RegisteredApps)

# Authentication

Authentication is a bit funky.