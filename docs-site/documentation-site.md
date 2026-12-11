### Docs Site
Docs site: https://docs.wizglobal.co.ke
Repo name: https://github.com/fredrickwiz/docs -> TO BE UPDATED TO POINT TO NEW REPO

**NOTE**: This docs site is not hosted on any server, Mintlify automatically builds the site on their infrastructure with the help of a GitHub app integrated with the docs repo

![Installed Github Apps - Mintlify](./installed_github_apps.png)



#### Cloudflare TXT and CNAME Records

| Type        | Name                         | Value                                       |
| ----------- | ---------------------------- | ------------------------------------------- |
| TXT         | _acme-challenge.docs         | bjHeoxB0JYNL0tZaM3wFwEkchVi033-NjrwN3xx278U |
| TXT         | _cf-custom-hostname.docs     | 7b0d1e9c-285c-4d7e-ab0f-169704bbe457        |
| CNAME       | docs                         | cname.mintlify.builders                     |


Where this values can be found so that they can be updated in Cloudflare in case of any issues: https://app.mintlify.com/wizglobalkenya/wizglobalkenya/settings/project/custom-domain

![Domain setup](./domain_setup.png)

**Tip**: In case you need to see the values above again, delete (remove) the subdomain from Mintlify dashboard and add it again, the TXT and CNAME values will be displayed

#### How to update the documentation pages

1. Prerequisites: Make sure you have NodeJS and Mint CLI installed:
Install NodeJS through: https://nodejs.org/en/download

Install Mint CLI using:
```bash
npm i -g mint
```


2. Clone the docs repo

```bash
git clone https://github.com/username/docs.git
```

3. Preview the site:
```bash
cd /path/to/docs/folder

mint dev
```
Open the site in the browser

4. Add/Edit a page:
- Open the `docs.json` file located at the root of the documentation project directory. Have a look at navigation, tabs, and groups to understand where each page is
- Each page has a markdown-like syntax
- Refer to the official site for learning how use various components: https://www.mintlify.com/docs/quickstart
