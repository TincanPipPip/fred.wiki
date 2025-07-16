

##  Requirements

- [DDev](https://ddev.readthedocs.io/en/stable/) - This provides the local development environment
- Node.js (min version 12.x)

## Installation

1. From the Pantheon dashboard create a [new site](https://dashboard.pantheon.io/sites/create)
	- Choose a concise name for the project
	- Set the organisation to `Williams Commerce`
	- Set the region to `European Union`
2. Choose `Fred` as the upstream
3. Once complete, visit the dashboard, hit `Visit development site` and install Wordpress
	- Set username to `dp_admin`, and email to `dp_admin@un.titled.co.uk`, ensure a [secure password](https://passwordsgenerator.net/) is used
	- Make sure the credentials are saved to [TClients](http://tclients.wclprod.com/)
4. Once installed, navigate to `/wp-admin/options-general.php?page=wpcfm` and select `Pull` to the `Fred` bundle
5. Then navigate to `/wp-admin/themes.php` and activate `Pippip` theme
6. Finally navigate to `/wp-admin/edit.php?post_type=acf-field-group&post_status=sync` and sync all custom fields
7. Create a backup in the Pantheon dashboard (you can leave this running whilst you continue the next steps)
8. Clone the repo to your local machine
9. From the project root directory run `ddev config`, entering a site name (use the site name as set in Pantheon), the defualt option as *Docroot Location* and `wordpress` as *Project type*
10. Run `ddev start`
11. Edit `./.ddev/config.yaml` L15 to contain your Terminus machine code, e.g:
```yml
web_environment: ['TERMINUS_MACHINE_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxxx']
``` 
12. Duplicate & rename `./.ddev/providers/pantheon.yaml.example` to `./.ddev/providers/pantheon.yaml`, updating the project name on L42, e.g.
```yml
project: <pantheon_site_name>.dev
```
13. Run `ddev restart`
14. Ensure your changes to `./.ddev/config.yaml` aren't tracked in the repo, i.e.
```
git update-index --assume-unchanged .ddev/config.yaml
```
15. Duplicate `wp-config-ddev.php` and rename to `wp-config-local.php`
16. Download database SQL file from Pantheon, then import to your local `ddev` instance, e.g.
```
ddev import-db
```
_Note - this command will then ask you to direct it to the downloaded file, can simply following the prompts_

17. Replace the database url with your local one, e.g.
```
ddev wp search-replace dev-x.pantheonsite.io x.ddev.site
```
17. Update `./webpack.mix.js` L10 to contain your local development url, e.g.
```js
const hostname = '<site_name>.ddev.site'
```
18. Add, commit & push all changes to the repo 🍻

### WP-CLI & composer
- Using WP-CLI & composer commands via `ddev` is just a case of running `ddev composer x` or `ddev wp y`

## Theming & local development

### Theme build tools
- Run `npm i` from the site root directory
- Run `npm start` to begin local development
- Run `npm run-script production` before adding/commiting/pushing to the repo
