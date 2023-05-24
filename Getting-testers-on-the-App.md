### Onboarding Testers

The process of adding testers to the App works like this:

1. Provide a list of all testers. 
For each tester, we need to know:
- Name
- Cell number
- email address that is bound to a google account
- handset operating system (iOS or Android)

Once we have that list, the process is:

Outlined here in google's documentation: [here](https://firebase.google.com/docs/app-distribution/get-set-up-as-a-tester?platform=ios)

In short:
1. We add the tester
2. The Tester gets an email in install App Distribution
3. Tester downloads and installs the Firebase profile (settings > profile). In some cases users have to enable [Developer Mode](https://developer.apple.com/documentation/xcode/enabling-developer-mode-on-a-device)
4. Once it is installed, we get a note to say that the person has installed Firebase. We then have to rebuild the App, with their device ID's added to the tester list. 
5. We then redistribute the build of App, and your team get an email from us to notify them that the build is available. The email looks like this:
![image](https://github.com/artilectnz/documentation_v2/assets/94021439/25e4dc1b-6f41-4bbb-82ce-02436a62b417)

![Tester email](https://images.ctfassets.net/40leysf4q6zg/EwsFrF2UmO4FigJgBloqb/03b9410b40487a59ae89b7238821afeb/Tester_Email.png?h=250)
(i.e. a search on Firebase typically finds it)
6. From there, go to App Distribution - and download and then install the latest build:

![App Distribution](https://images.ctfassets.net/40leysf4q6zg/7pYk2zNieUtoBtjvqfdz4M/c7eb9c35e23ac65c0281e82614b70919/AppDistribution.jpeg?h=350)

