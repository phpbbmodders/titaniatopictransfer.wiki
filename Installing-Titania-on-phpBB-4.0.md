Titania Topic Transfer needs [Titania](https://github.com/phpbb/customisation-db) (the Customisation Database) on the same board. Titania's `4.0.x` branch does not install or run on phpBB 4.0 yet. Until fixes land upstream, you can use the `4.0.x-phpbb4-fixes` branch in the phpbbmodders fork, plus one manual step after Composer.

These are the steps the extension was tested with. They are a stopgap for testing on development boards. They are not an official Titania release.

## What the branch fixes

The branch is upstream `4.0.x` (at [`90184b6`](https://github.com/phpbb/customisation-db/commit/90184b629a7d5feba093115cfcd6d98e4f6be176)) plus nine commits:

| Commit | Fixes |
| --- | --- |
| Use a zero offset when starting the Titania URL migration | A migration step that passes no offset on its first run |
| Use the Symfony main request check in the Titania listener | A Symfony constant (`MASTER_REQUEST`) that phpBB 4.0's Symfony no longer has |
| Generate URLs using dedicated contribution routes | Links to a contribution's support, FAQ and manage pages |
| Use phpBB 4 Font Awesome classes in Titania templates | Missing icons |
| Let the database generate Titania object identifiers | New Titania records that fail to save on SQLite |
| Give the revisions_phpbb contrib index a name that is unique on phpBB 4.0 | An index name that clashes once phpBB 4.0 shortens table names |
| Return an exit code from Titania console commands | Console commands that fatal on Symfony Console 7 |
| Let Titania install on PostgreSQL and SQL Server | Install errors on PostgreSQL and SQL Server |
| Fit contrib_demo in SQL Server and quote its update for PostgreSQL | Two more install errors on those databases |

See the [full list of commits](https://github.com/phpbbmodders/customisation-db/compare/90184b6...4.0.x-phpbb4-fixes).

## Install

You need Git, Composer and PHP 8.2 or later, on a phpBB 4.0 board.

1. Get the branch into the board's `ext/phpbb/titania` folder:

   ```bash
   git clone -b 4.0.x-phpbb4-fixes https://github.com/phpbbmodders/customisation-db.git ext/phpbb/titania
   ```

2. Install Titania's libraries. Titania includes Composer, so run it from inside that folder:

   ```bash
   cd ext/phpbb/titania
   php composer.phar install
   ```

3. **Remove Titania's copy of Symfony Console:**

   ```bash
   rm -r vendor/symfony/console
   ```

   phpBB 4.0 ships Symfony Console 7. Titania requires `phpbb/epv` and `phpbb/translation-validator`, which only allow Console 6, so Composer installs Console 6.4 into Titania's `vendor/` folder. With both copies on the board, Titania's Console 6 is loaded in place of phpBB's Console 7 and the board stops with a fatal error. Removing Titania's copy leaves only phpBB's. Repeat this step every time you run Composer in that folder.

4. Copy `config.example.php` to `config.php` and set it up for your board. The test boards used this minimal file:

   ```php
   <?php

   if (!defined('IN_PHPBB'))
   {
   	exit;
   }

   $config = [
   	'phpbb_script_path' => '',
   	'titania_script_path' => '',
   ];
   ```

5. In the ACP, enable **Titania** first, then **Titania Topic Transfer**.

## What was tested

Claude tested this setup on phpBB 4.0.0-a3-dev boards built with [seed-forum](https://github.com/phpbbmodders/seed-forum), on SQLite, MySQL, MariaDB, PostgreSQL and SQL Server. On each board Titania installed and enabled, and Titania Topic Transfer passed its 22 feature checks. A fresh `composer install` from the branch produced the same packages the boards used.

**Not tested:** Titania's own checks on uploaded revisions, which use EPV and the translation validator, with phpBB's Console 7 in place of Console 6. Contribution support topics and posting were tested; revision uploads were not.

## Upstream

The Console clash and these fixes are reported in [phpbb/customisation-db#466](https://github.com/phpbb/customisation-db/issues/466). Once Titania's `4.0.x` branch runs on phpBB 4.0 without these steps, this page will say so and the fork branch will no longer be needed.
