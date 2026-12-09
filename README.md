# Bagisto-item-online-users
Visitors checking item counter
Create functionality to identify how many other users are checking particular product. This information is then shown on item page to make items more attractive. Module calculate number of users based on their IP address those has opened item page in last 30 minutes. Message is shown on product details page in format "XY people currently watching this item.", in order to make item more attractive and that other people are checking same item as well - There are many configuration options for message box:
<ul dir="auto">
<li>Threshold limit - define for how many minutes is user considered as "online" for listing.
</li>
<li>Type of box - floating or inline</li>
<li>Color scheme - dark or light</li>
<li>Position - select corner for floating box</li>
<li>Hook, Automatic fade out, Count only logged</li>
</ul>

# Requirements::
<ul dir="auto">
<li>PHP: 8.3 or higher</li>
<li>Bagisto: v2.4.* or higher</li>
<li>Composer: 1.6.5 or higher</li>
</ul>

# Installation::<hr>
<ul dir="auto">
<li>Create a folder named Custom under packages></li>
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
  
</ul>











