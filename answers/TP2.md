# TP2 Answers

## Exercise Questions

**Q1.** TypeScript reports:

> Property 'claimed' is missing in type '{ id: string; title: string; place: string; }' but required in type 'Item'.

The app's old starter items are objects with `id`, `title`, and `place`, but `Item` now requires the additional `claimed: boolean` field. TypeScript therefore detects that the old objects no longer match the updated `Item` type.

**Q2.** The counter line shows the total number of reported items and how many are not yet claimed, for example: `3 items reported · 2 still waiting for their owner`. The footer shows `Running on`, followed by the current platform from `Platform.OS`. It comes from React Native's `Platform` API: `ios` on iOS, `android` on Android, and `web` in the browser.

**Q3.** The add screen does not pass data directly to the home screen. It calls `addItem(...)`, which updates the shared `items` state in `ItemsContext`. The home screen uses `useItems()` and re-renders automatically when that context state changes.

**Q4.** The detail screen uses Expo Router's `useLocalSearchParams<{ id: string }>()` hook to read the dynamic route parameter `id`. It then finds the matching item with `items.find(...)`.

**Q5.** Turning on the switch changes `claimed` from `false` to `true` in the shared context. The card becomes faded, shows `✓ Claimed`, and the waiting counter decreases by one. The React Native `Switch` is native: on iOS a classmate will see an iOS-style switch, while on Android they see Android's native switch.

**Q6.** `/item/999` shows `This item does not exist (anymore).` and a `Back to the list` link. `Alert.alert(...)` is a native dialog API and does not appear in a browser; on the web the Remove button therefore has no visible confirmation dialog.

**Q7.** Removing an item calls `removeItem(item.id)`, which filters it out of the shared `items` array. The detail screen returns to the previous screen with `router.back()`, and the home counter/list update from the context.

**Q8.** `/item/[id]` uses `removeItem(id)` or `toggleClaimed(id)` and can return to the list. `Alert.alert` is used by the Remove action to confirm destructive removal before calling `removeItem`.

## Exercise 8: Navigation Map

```text
/ (src/app/index.tsx)
  - Report an item -> /add
  - Tap an item card -> /item/[id]
  - Uses: useItems().items
  - Context functions used: reads items (no mutation itself)

/add (src/app/add.tsx)
  - Save -> adds item -> router.back() -> /
  - Uses: useItems().addItem(data)

/item/[id] (src/app/item/[id].tsx)
  - Switch -> toggleClaimed(id)
  - Remove -> confirmation -> removeItem(id) -> router.back() -> /
  - Invalid id -> not-found message -> Link "/" -> /
  - Uses: useItems().items, toggleClaimed(id), removeItem(id)
```

## Final Questions

**1. Why did the list have to move from `index.tsx` into a context?**

The list is shared state used by multiple screens. Moving it to `ItemsContext` lets the home, add, and detail screens read and update the same data. Otherwise, adding or changing an item in one screen would not update another screen reliably.

**2. What do the square brackets in `item/[id].tsx` mean?**

They define a dynamic Expo Router route segment. `[id]` matches a variable URL segment such as `/item/42`, and `useLocalSearchParams()` reads it as `id`.

**3. What does `router.back()` do to the stack?**

It removes the current top screen and returns to the previous screen in the navigation stack, with an animated stack-back action.