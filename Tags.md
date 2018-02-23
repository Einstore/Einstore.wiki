Tags are very important part of the platform, they are the heart and soul of Boost. Tags are used to sort and find the right build you are looking for, to identify a release or to inform your testers of what is included in the build.

When uploading the build you can specify any number of tags like versions of specific libraries, API integrations or just whatever else you might think of.

Adding a tag to your upload from any CI is super easy, just add them to your curl (or any other program of your preference) and you are good to go. An example curl upload could look like this:

```ruby
curl https://api.appstorehq.net\
	-f /build/folder/Boost-Client.apk\
	-p “tag=crashlytics_1.35”
	-p “tag=bumpup_2.0”
	-p “tag=ci_build&example tag”
	-p “tag=Branch: master”
```

Previous example will upload called `Boost-Client.apk` into your appstore and creates following tags: `crashlytics_1.35`, `bumpup_2.0`, `ci_build`, `example tag` and `Branch: master`. You can later search your appstore and filter builds by them.
