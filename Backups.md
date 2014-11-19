It is always a good idea to set up backups for your git repositories. Here's a nifty and clean way to set up daily backups for all your git repositories, along with email notifications, gzip compression, Amazon S3 storing and cycling old for new backups.

First, we'll need a recent version of Ruby. If Ruby isn't already installed on your machine, simply run the following:

```sh
apt-get update && apt-get upgrade -y
apt-get install -y python-software-properties	software-properties-common
apt-add-repository ppa:brightbox/ruby-ng
apt-get update
apt-get install -y ruby rubygems ruby-switch ruby1.9.3 ruby1.9.1-dev \
  libxml2 libxslt-dev libxml2-dev libopenssl-ruby
```

What this will do, is it will add a 3rd party repository Ruby, provided by Brightbox Systemd Ltd. It includes up-to-date Ruby versions which you can install directly through the apt package manager. After adding it and updating the repository list, we can simply install the latest 1.9.x Ruby (Ruby 1.9.3). We also include some other packages which are required for compiling certain extensions that come with the gems we'll be installing.

With Ruby installed, let us set up our backup system.

```sh
gem install backup fog mail
```

We'll be using `backup` for performing backups. We'll use `mail` with `backup` to send email notifications after each backup operation. We'll use `fog` with `backup` to send the backups to Amazon S3.

Note that Backup is flexible can support a few other storage locations, including Rackspace, Dropbox, etc. The same goes for the notifier, you can use Email, Twitter or a few other notification solutions. We'll stick to mail and Amazon S3 for this guide.

It is recommended that you become root before proceeding. Become root with the following command if you aren't already:

```sh
sudo su
```

Generate the initial Backup configuration and model.

```sh
backup generate:config
backup generate:model --trigger gitrepositories \
  --archives --compressors=gzip --notifiers=mail --storages=s3
```

This should generate a configuration file in `/root/Backup/models/`. Basically what you want is the following:

```rb
Backup::Model.new(:gitrepositories, 'git repository backups') do
  split_into_chunks_of 500

  archive :git do |archive|
    archive.add "/home/git/"
  end

  store_with S3 do |s3|
    s3.access_key_id     = "YOUR_ACCESS_KEY_ID"
    s3.secret_access_key = "YOUR_SECRET_ACCESS_KEY"
    s3.region            = "us-east-1"
    s3.bucket            = "your_bucket_name"
    s3.path              = "/backup"
    s3.keep              = 30
  end

  compress_with Gzip

  notify_by Mail do |mail|
    mail.on_success           = true
    mail.on_warning           = true
    mail.on_failure           = true

    mail.from                 = "your@email.com"
    mail.to                   = "your@email.com"
    mail.address              = "smtp.gmail.com"
    mail.port                 = 587
    mail.domain               = "repositories.example.com"
    mail.user_name            = "username@email.com"
    mail.password             = "password"
    mail.authentication       = "plain"
    mail.enable_starttls_auto = true
  end
end
```

Just fill out all the settings. Once done, try it out by running:

```sh
backup perform -t gitrepositories
```

If all goes well, you should have received an email, and the backup should have been stored on your Amazon S3 account in the specified bucket under /backups.

Check out https://github.com/meskyanichi/backup for more information.

Now let's set up cron to automatically invoke this command every day. First, check to see where exactly backup has been installed on your machine.

```sh
which backup
```

You'll likely see the following:

```sh
/usr/local/bin/backup
```

Copy this path and we'll use it in the crontab. Edit the crontab by running:

```sh
crontab -e
```

Add this line to the crontab:

```sh
0 0 * * * /bin/bash -l -c '/usr/local/bin/backup perform -t gitrepositories'
```

Save and close. Now you should have set up daily backups of your entire /home/git directory. This is nice because if you experience any data loss due to for example hardware failures, just spin up or reset the server, create the git user again and simply extract the `git.tar.gz` to the `/home/git` directory to restore all your repositories and ssh configuration.
