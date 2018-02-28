# Why does Git need my name and email?

Git uses your name and email address to mark the author of the changes. By setting your name and email, future commits made from your machine will be attributed to you. When you push these up to GitHub, it will attribute the changes to your account as well.

This can be especially useful when collaborating on projects, so others can review changes and see who changed what.

> **Be sure to keep the quotes when running these commands**

# Setting your name

Run this command at your terminal:

```
git config --global user.name "NAME HERE"
```

# Setting your email

If you want to prevent your email address from being spread across the internet, it is recommended that you use GitHub's privacy email address feature to keep your email private. 

You can find your GitHub privacy email here: [https://github.com/settings/emails](https://github.com/settings/emails)

If you don't want to use the privacy feature, you can use the email address that you used to sign up for GitHub instead.

> **Double check this email address. If you make an error, your commits will not be attributed to your account.**

Run this command at your terminal:

```
git config --global user.email "PUT.PRIVACY@EMAIL.HERE"
```

# School Network Issues

If you're using Git on a school-issued computer or on the school network, you're likely to see some security errors due to the usage of [SSL Inspection](https://www.paloaltonetworks.com/features/decryption). Let me know if you experience these issues -- we'll have to make a security exception by installing a the school's root certificate on your machine.
