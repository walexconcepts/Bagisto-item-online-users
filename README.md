# Bagisto-item-online-users
Visitors checking item counter

# Requirements::
<ul dir="auto">
<li>PHP: 8.3 or higher</li>
<li>Bagisto: v2.4.* or higher</li>
<li>Composer: 1.6.5 or higher</li>
</ul>

# Installation::<hr>
<ul dir="auto">
<li>Create a folder named Custom under package></li>
<li>Download and extract the zip file into Custom folder</li>
<li>composer.json: Add "Custom\\ItemOnlineUsers\\": "packages/Custom/ItemOnlineUsers/src/" under "autoload" -> "psr-4"
</li>
<li>bootstrap/providers.php (or config/app.php): Register Custom\ItemOnlineUsers\Providers\ItemOnlineUsersServiceProvider::class
</li>
<li>Run Artisan commands (targeting the migration path directly so the unrelated agent_conversations table doesn't interfere):
  <ul>
  <li>composer dump-autoload</li>
  <li>php artisan migrate --path=packages/Custom/ItemOnlineUsers/src/Database/Migrations/2026_12_09_000001_create_product_online_views_tables.php
  </li>
  <li>php artisan optimize:clear</li>
  </ul>
</li>
  

<li><a href="https://github.com/walexconcepts/wordpress-webdesign-calculator">Webdesign Calculator</a></li>
</ul>











