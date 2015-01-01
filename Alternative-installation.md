If you do not have an AWS S3 account, or do not use Digital Ocean for hosting, you'll have to take a slightly different approach to setting up your Mybema instance. This means you'll lose out on the one-command generator, but creation will still be relatively simple. Follow the instructions on the homepage of this repository and skip the steps that don't apply to you.

If you don't use Digitalocean
-----------------------------
If you are planning on using a different hosting provider, first copy the file:

    playbooks/hosts.example 

to a file called:

    playbooks/hosts

Then spin up your VPS and replace the `255.255.255.255` IP address in the file with the public IP of your VPS. Once that's done, run these 2 commands and your Mybema instance will be ready:

    ansible-playbook playbooks/bootstrap.yml -i playbooks/hosts

When that's done, you can run:

    ansible-playbook playbooks/setup.yml -i playbooks/hosts -K

If you don't use Amazon S3
--------------------------
You'll need to SSH into your VPS and open up the following file in vim:

    vim /home/deploy/mybema/config/initializers/carrierwave.rb

Then simply replace line 6 from:

    config.storage = :fog

to:

    config.storage = :file

Once that's done, you'll need to restart puma. To do that, first find the PID:

    ps aux | grep puma.sock

The PID will be the first number after the word "deploy" in the first line. Assuming it was 1234, then you can run the following command to restart it:

    kill -s SIGUSR2 1234

Everything should now be working as it should.