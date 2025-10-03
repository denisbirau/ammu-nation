# Ammu-Nation Mobile Store App (GTA Inspired)

## 1. Short Description  
The Ammu-Nation mobile application will serve as a digital storefront for players of the GTA series, allowing them to browse, purchase, and manage in-game weapons, ammunition, and gear directly through a mobile interface. The app is designed to provide a smooth and simple shopping experience for players who want to interact with the Ammu-Nation store outside the game.  
Even though it feels like a "real" shopping app, it connects directly to the in-game universe, making it both fun and practical. Players can check out new items, keep track of their owned equipment, and manage purchases on the go.  

---

## 2. Domain Details (Entity: Weapon Item)  
The primary entity that will be stored and managed is a **Weapon Item**. Each weapon/item in the store will have the following fields:

- **Item ID**: A unique identifier for each weapon or item.  
- **Name**: The display name of the weapon (e.g., "Pistol", "Assault Rifle").  
- **Category**: The type of weapon or item (e.g., Handgun, Rifle, Explosives).  
- **Price**: The in-game currency cost for purchasing the item.  
- **Description**: A short description of the weapon, including special features.  
- **Stock Quantity**: Number of units available (simulated for store realism).  
- **Image URL**: A link to the item’s image that will be shown in the app.  

---

## 3. CRUD Operations  

### Create  
- **Action**: Add a new weapon/item to the store inventory.  
- **Details**: Admins (or in-game managers) can input item details (name, price, category, description, stock).  
- **User Example**: The Ammu-Nation manager adds a new "Combat Shotgun" into the store catalog.  

### Read  
- **Action**: View and browse the available weapons/items.  
- **Details**: Users can see a list of all items with their names, prices, categories, and descriptions.  
- **User Example**: A player opens the app to see if the "Sniper Rifle" is available and how much it costs.  

### Update  
- **Action**: Modify details of an existing weapon/item.  
- **Details**: Admin can edit price, description, or stock quantity.  
- **User Example**: The store reduces the price of "Micro SMG" from $3,000 to $2,500 for a promotion.  

### Delete  
- **Action**: Remove a weapon/item from the inventory.  
- **Details**: Admin can delete an outdated or discontinued weapon.  
- **User Example**: The "Molotov Cocktail" is removed from the app because it is no longer available.  

---

## 4. Persistence Details  

The app will synchronize data both locally and on the server:  

- **Local Database (on device):**  
  - Store user’s browsing history.  
  - Cache item list for offline access.  
  - Save temporary changes to cart or favorites.  

- **Server (central database):**  
  - Persist weapon/items added by admin (Create).  
  - Persist item updates such as price changes or stock (Update).  
  - Persist deletions of weapons/items (Delete).  
  - Sync purchase history across all devices.  

Both local and server storage will persist **at least 3 operations**:  
- Create (new items).  
- Update (changes to items).  
- Delete (removal of items).  

---

## 5. Offline Behavior Scenarios  

### Create (Offline)  
If an admin adds a new item offline, the app stores the item locally. Once the device reconnects to the internet, the new item is automatically uploaded to the server.  

### Read (Offline)  
If a player opens the app offline, they will see the **last synced list of weapons/items** cached on their device. No real-time updates are available until connection is restored.  

### Update (Offline)  
If an admin edits a weapon’s price offline, the change is saved locally and marked as “pending.” When the connection returns, the app automatically syncs the updated information with the server.  

### Delete (Offline)  
If an admin removes a weapon offline, the deletion is stored locally but marked “pending.” Once online, the server removes the item and syncs across all devices.  

---

## 6. App Mockup Screens  

The following mockups represent the basic design of the Ammu-Nation store app:  

1. **Weapon List Screen** – displays a scrollable list of available weapons, with name, price, and image preview.  
2. **Add/Edit Weapon Screen** – allows admins to add a new weapon or edit existing details such as price and description.  

**Screenshots:**  
- [List Screen Mockup](./mockups/list_screen.png)  
- [Add/Edit Screen Mockup](./mockups/add_edit_screen.png)  
