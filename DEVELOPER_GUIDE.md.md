# FoliaEconomyX v2.0 - Developer Guide

## API Documentation

### Table of Contents
- [Getting Started](#getting-started)
- [Maven/Gradle Setup](#maven--gradle-setup)
- [Core API](#core-api)
- [Economy Manager](#economy-manager)
- [Currency System](#currency-system)
- [Storage API](#storage-api)
- [Events](#events)
- [Code Examples](#code-examples)
- [Best Practices](#best-practices)

---

## Getting Started

FoliaEconomyX provides a comprehensive API for developers to integrate economy features into their plugins.

### Key Features
- **Thread-Safe** - All operations safe for Folia's region threading
- **Async Support** - CompletableFuture-based storage operations
- **Multi-Currency** - Full support for multiple currencies
- **Vault Compatible** - Implements Vault Economy API
- **Event System** - Listen to economy events
- **Type-Safe** - Strong typing with Currency objects

---

## Maven / Gradle Setup

### Add Repository

**Maven (pom.xml)**:
```xml
<repositories>
    <repository>
        <id>your-repo</id>
        <url>https://your-maven-repo.com/</url>
    </repository>
</repositories>
```

**Gradle (build.gradle)**:
```gradle
repositories {
    maven { url 'https://your-maven-repo.com/' }
}
```

### Add Dependency

**Maven**:
```xml
<dependency>
    <groupId>com.yourname</groupId>
    <artifactId>foliaeconomyx</artifactId>
    <version>2.0.0</version>
    <scope>provided</scope>
</dependency>
```

**Gradle**:
```gradle
dependencies {
    compileOnly 'com.yourname:foliaeconomyx:2.0.0'
}
```

### Add to plugin.yml
```yaml
depend: [FoliaEconomyX]
# or
softdepend: [FoliaEconomyX]
```

---

## Core API

### Getting the API

```java
import com.yourname.foliaeconomyx.FoliaEconomyX;
import com.yourname.foliaeconomyx.api.EconomyManager;
import com.yourname.foliaeconomyx.currency.CurrencyManager;

public class YourPlugin extends JavaPlugin {
    
    private FoliaEconomyX economyAPI;
    private EconomyManager economy;
    private CurrencyManager currencies;
    
    @Override
    public void onEnable() {
        // Get FoliaEconomyX instance
        Plugin plugin = getServer().getPluginManager().getPlugin("FoliaEconomyX");
        
        if (plugin == null || !(plugin instanceof FoliaEconomyX)) {
            getLogger().severe("FoliaEconomyX not found!");
            getServer().getPluginManager().disablePlugin(this);
            return;
        }
        
        economyAPI = (FoliaEconomyX) plugin;
        economy = economyAPI.getEconomyManager();
        currencies = economyAPI.getCurrencyManager();
        
        getLogger().info("Successfully hooked into FoliaEconomyX!");
    }
}
```

---

## Economy Manager

### Basic Operations

#### Check Balance
```java
import java.util.UUID;

UUID playerUUID = player.getUniqueId();
String currencyId = "dollars";

// Get balance
double balance = economy.getBalance(playerUUID, currencyId);
System.out.println("Balance: " + balance);

// Check if has amount
boolean hasEnough = economy.has(playerUUID, currencyId, 100.0);
if (hasEnough) {
    player.sendMessage("You have enough money!");
}
```

#### Deposit Money
```java
UUID playerUUID = player.getUniqueId();
String currencyId = "dollars";
double amount = 1000.0;

// Deposit (add money)
boolean success = economy.deposit(playerUUID, currencyId, amount);

if (success) {
    player.sendMessage("Added $" + amount + " to your account!");
    double newBalance = economy.getBalance(playerUUID, currencyId);
    player.sendMessage("New balance: $" + newBalance);
} else {
    player.sendMessage("Failed to deposit! Max balance exceeded?");
}
```

#### Withdraw Money
```java
UUID playerUUID = player.getUniqueId();
String currencyId = "dollars";
double amount = 500.0;

// Check if has enough
if (!economy.has(playerUUID, currencyId, amount)) {
    player.sendMessage("Insufficient funds!");
    return;
}

// Withdraw (remove money)
boolean success = economy.withdraw(playerUUID, currencyId, amount);

if (success) {
    player.sendMessage("Withdrew $" + amount + " from your account!");
} else {
    player.sendMessage("Failed to withdraw!");
}
```

#### Set Balance
```java
UUID playerUUID = player.getUniqueId();
String currencyId = "dollars";
double newBalance = 50000.0;

// Set exact balance
economy.setBalance(playerUUID, currencyId, newBalance);
player.sendMessage("Balance set to $" + newBalance);
```

#### Transfer Between Players
```java
UUID fromUUID = sender.getUniqueId();
UUID toUUID = receiver.getUniqueId();
String currencyId = "dollars";
double amount = 100.0;

// Check if sender has enough
if (!economy.has(fromUUID, currencyId, amount)) {
    sender.sendMessage("You don't have enough money!");
    return;
}

// Transfer
boolean success = economy.transfer(fromUUID, toUUID, currencyId, amount);

if (success) {
    sender.sendMessage("Sent $" + amount + " to " + receiver.getName());
    receiver.sendMessage("Received $" + amount + " from " + sender.getName());
} else {
    sender.sendMessage("Transfer failed!");
}
```

### Multi-Currency Operations

#### Get All Balances
```java
UUID playerUUID = player.getUniqueId();

// Get all currency balances
Map<String, Double> balances = economy.getAllBalances(playerUUID);

for (Map.Entry<String, Double> entry : balances.entrySet()) {
    String currencyId = entry.getKey();
    double balance = entry.getValue();
    
    Currency currency = currencies.getCurrency(currencyId);
    player.sendMessage(currency.getSymbol() + balance + " " + currency.getNamePlural());
}
```

#### Get Top Balances
```java
String currencyId = "dollars";
int limit = 10;

// Get top 10 richest players
Map<UUID, Double> topBalances = economy.getTopBalances(currencyId, limit);

int rank = 1;
for (Map.Entry<UUID, Double> entry : topBalances.entrySet()) {
    OfflinePlayer player = Bukkit.getOfflinePlayer(entry.getKey());
    double balance = entry.getValue();
    
    System.out.println("#" + rank + " " + player.getName() + ": $" + balance);
    rank++;
}
```

---

## Currency System

### Currency Object

```java
import com.yourname.foliaeconomyx.currency.Currency;
import com.yourname.foliaeconomyx.currency.CurrencyType;

// Get currency
Currency currency = currencies.getCurrency("dollars");

if (currency == null) {
    System.out.println("Currency not found!");
    return;
}

// Currency properties
String id = currency.getId();                      // "dollars"
String name = currency.getNameSingular();          // "Dollar"
String plural = currency.getNamePlural();          // "Dollars"
String symbol = currency.getSymbol();              // "$"
CurrencyType type = currency.getType();            // REGULAR or DONATE
double startingBalance = currency.getStartingBalance();
double maxBalance = currency.getMaxBalance();
boolean allowNegative = currency.isAllowNegative();
boolean allowTransfer = currency.isAllowTransfer();
int decimalPlaces = currency.getDecimalPlaces();
boolean enabled = currency.isEnabled();

// Format amount
double amount = 1234.56;
String formatted = currency.formatAmount(amount);  // "$1234.56"
player.sendMessage(formatted);
```

### Currency Types

```java
// Check if currency is donate type
if (currency.getType() == CurrencyType.DONATE) {
    // This is a premium currency
    int confirmations = currency.getRequireConfirmation();  // 3
    int timeout = currency.getConfirmationTimeout();        // 30 seconds
    
    player.sendMessage("This currency requires " + confirmations + " confirmations!");
}

// Check if needs confirmation for amount
double amount = 1000.0;
if (currency.needsConfirmation(amount)) {
    player.sendMessage("This transfer requires confirmation!");
}
```

### Working with Multiple Currencies

```java
// Get all currencies
Collection<Currency> allCurrencies = currencies.getAllCurrencies();

for (Currency currency : allCurrencies) {
    if (!currency.isEnabled()) continue;
    
    double balance = economy.getBalance(playerUUID, currency.getId());
    player.sendMessage(currency.formatAmount(balance));
}

// Get currency IDs
Set<String> currencyIds = currencies.getCurrencyIds();
// ["dollars", "gold", "gems", "crystals"]

// Get default currency
Currency defaultCurrency = currencies.getDefaultCurrency();

// Get currency count
int total = currencies.getTotalCurrencies();
System.out.println("Total currencies: " + total);
```

---

## Storage API

### Direct Storage Access

```java
import com.yourname.foliaeconomyx.storage.BalanceStorage;
import java.util.concurrent.CompletableFuture;

BalanceStorage storage = economy.getStorage();

// Get storage type
String type = storage.getType();  // "YAML" or "MySQL"

// Async operations
CompletableFuture<Void> saveFuture = storage.save();
saveFuture.thenRun(() -> {
    System.out.println("Data saved successfully!");
});

CompletableFuture<Void> loadFuture = storage.load();
loadFuture.thenRun(() -> {
    System.out.println("Data loaded successfully!");
});

// Get all accounts
Set<UUID> allAccounts = storage.getAllAccounts();
System.out.println("Total accounts: " + allAccounts.size());

// Get currency-specific balances
Map<UUID, Double> dollarsBalances = storage.getCurrencyBalances("dollars");
```

### Custom Storage Implementation

```java
import com.yourname.foliaeconomyx.storage.BalanceStorage;

public class CustomStorage implements BalanceStorage {
    
    @Override
    public void initialize() {
        // Initialize your storage
    }
    
    @Override
    public CompletableFuture<Void> load() {
        return CompletableFuture.runAsync(() -> {
            // Load data from your storage
        });
    }
    
    @Override
    public CompletableFuture<Void> save() {
        return CompletableFuture.runAsync(() -> {
            // Save data to your storage
        });
    }
    
    @Override
    public double getBalance(UUID uuid, String currency) {
        // Return balance from your storage
        return 0.0;
    }
    
    // Implement other methods...
}
```

---

## Events

### Transaction Events (Future Feature)

```java
import com.yourname.foliaeconomyx.events.TransactionEvent;
import com.yourname.foliaeconomyx.events.TransferEvent;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;

public class EconomyListener implements Listener {
    
    @EventHandler
    public void onTransaction(TransactionEvent event) {
        UUID player = event.getPlayer();
        String currency = event.getCurrency();
        double amount = event.getAmount();
        double newBalance = event.getNewBalance();
        
        System.out.println(player + " balance changed: " + amount);
    }
    
    @EventHandler
    public void onTransfer(TransferEvent event) {
        UUID from = event.getFrom();
        UUID to = event.getTo();
        double amount = event.getAmount();
        
        // Cancel event if needed
        if (amount > 100000) {
            event.setCancelled(true);
        }
    }
}
```

---

## Code Examples

### Shop Plugin Integration

```java
public class ShopPlugin extends JavaPlugin implements Listener {
    
    private EconomyManager economy;
    private CurrencyManager currencies;
    
    @Override
    public void onEnable() {
        // Hook into FoliaEconomyX
        FoliaEconomyX eco = (FoliaEconomyX) getServer().getPluginManager().getPlugin("FoliaEconomyX");
        this.economy = eco.getEconomyManager();
        this.currencies = eco.getCurrencyManager();
    }
    
    public void buyItem(Player player, ItemStack item, double price) {
        UUID uuid = player.getUniqueId();
        String currency = "dollars";
        
        // Check if player has enough money
        if (!economy.has(uuid, currency, price)) {
            player.sendMessage("§cYou need $" + price + " to buy this item!");
            double balance = economy.getBalance(uuid, currency);
            player.sendMessage("§cYour balance: $" + balance);
            return;
        }
        
        // Withdraw money
        if (economy.withdraw(uuid, currency, price)) {
            // Give item
            player.getInventory().addItem(item);
            player.sendMessage("§aPurchased " + item.getType() + " for $" + price);
            
            double newBalance = economy.getBalance(uuid, currency);
            player.sendMessage("§aNew balance: $" + newBalance);
        } else {
            player.sendMessage("§cTransaction failed!");
        }
    }
}
```

### Salary/Reward System

```java
public class SalaryPlugin extends JavaPlugin {
    
    private EconomyManager economy;
    
    public void paySalary(Player player, double amount) {
        UUID uuid = player.getUniqueId();
        String currency = "dollars";
        
        // Give salary
        if (economy.deposit(uuid, currency, amount)) {
            Currency curr = currencies.getCurrency(currency);
            player.sendMessage("§aReceived salary: " + curr.formatAmount(amount));
        }
    }
    
    public void startAutoSalary() {
        // Pay salary every hour
        getServer().getGlobalRegionScheduler().runAtFixedRate(
            this,
            task -> {
                for (Player player : Bukkit.getOnlinePlayers()) {
                    if (player.hasPermission("salary.receive")) {
                        paySalary(player, 1000.0);
                    }
                }
            },
            72000L,  // 1 hour
            72000L
        );
    }
}
```

### Auction House Integration

```java
public class AuctionPlugin extends JavaPlugin {
    
    private EconomyManager economy;
    
    public void createAuction(Player seller, ItemStack item, double price) {
        UUID sellerUUID = seller.getUniqueId();
        String currency = "dollars";
        
        // Store auction
        auctions.put(item, new Auction(sellerUUID, price));
        seller.sendMessage("§aAuction created for $" + price);
    }
    
    public void buyAuction(Player buyer, ItemStack item) {
        Auction auction = auctions.get(item);
        UUID buyerUUID = buyer.getUniqueId();
        UUID sellerUUID = auction.getSeller();
        double price = auction.getPrice();
        String currency = "dollars";
        
        // Check if buyer has enough
        if (!economy.has(buyerUUID, currency, price)) {
            buyer.sendMessage("§cInsufficient funds!");
            return;
        }
        
        // Transfer money from buyer to seller
        if (economy.transfer(buyerUUID, sellerUUID, currency, price)) {
            // Give item to buyer
            buyer.getInventory().addItem(item);
            buyer.sendMessage("§aPurchased item for $" + price);
            
            // Notify seller
            OfflinePlayer seller = Bukkit.getOfflinePlayer(sellerUUID);
            if (seller.isOnline()) {
                seller.getPlayer().sendMessage("§aYour item sold for $" + price);
            }
            
            auctions.remove(item);
        }
    }
}
```

---

## Best Practices

### 1. Always Check Return Values

```java
// BAD: Ignoring return value
economy.withdraw(uuid, currency, amount);

// GOOD: Check if operation succeeded
if (economy.withdraw(uuid, currency, amount)) {
    player.sendMessage("Success!");
} else {
    player.sendMessage("Failed!");
}
```

### 2. Verify Player Has Enough Before Withdrawing

```java
// GOOD: Check before withdrawing
if (economy.has(uuid, currency, amount)) {
    economy.withdraw(uuid, currency, amount);
} else {
    player.sendMessage("Insufficient funds!");
}
```

### 3. Handle Null Currency

```java
// GOOD: Check for null
Currency currency = currencies.getCurrency("dollars");
if (currency == null) {
    player.sendMessage("Currency not found!");
    return;
}

// Now safe to use currency
String formatted = currency.formatAmount(balance);
```

### 4. Use Async for Heavy Operations

```java
// GOOD: Async for database operations
CompletableFuture.runAsync(() -> {
    Map<UUID, Double> topPlayers = economy.getTopBalances("dollars", 100);
    
    // Process results on main thread if needed
    Bukkit.getScheduler().runTask(plugin, () -> {
        displayTopPlayers(topPlayers);
    });
});
```

### 5. Cache Currency Objects

```java
// GOOD: Cache currencies
private final Map<String, Currency> currencyCache = new HashMap<>();

public Currency getCurrency(String id) {
    return currencyCache.computeIfAbsent(id, 
        k -> currencies.getCurrency(k));
}
```

### 6. Respect Donate Currency Confirmations

```java
// GOOD: Check if currency needs confirmation
Currency currency = currencies.getCurrency("gems");

if (currency.getType() == CurrencyType.DONATE) {
    if (!player.hasPermission("bypass.confirmation")) {
        player.sendMessage("This requires confirmation!");
        // Implement confirmation system
        return;
    }
}
```

---

## Thread Safety

### Folia Compatibility

FoliaEconomyX is fully thread-safe for Folia's region-based threading:

```java
// SAFE: All operations are thread-safe
economy.deposit(uuid, currency, amount);
economy.withdraw(uuid, currency, amount);
economy.transfer(from, to, currency, amount);

// Internal implementation uses ConcurrentHashMap
// and synchronized blocks where needed
```

### Async Operations

```java
// Storage operations return CompletableFuture
CompletableFuture<Void> future = storage.save();

future.thenRun(() -> {
    System.out.println("Saved!");
}).exceptionally(throwable -> {
    throwable.printStackTrace();
    return null;
});
```

---

## API Changelog

### v2.0.0
- Initial API release
- EconomyManager API
- CurrencyManager API
- Storage API
- Thread-safe operations
- CompletableFuture support

---

## Support

### Getting Help

**Documentation**: Check this guide and JavaDocs
**Examples**: See code examples above
**Issues**: Report bugs on GitHub (when published)

### Contributing

Want to contribute?
1. Fork the repository
2. Create feature branch
3. Submit pull request

---

**Happy Coding!** 
