# Xsolla IAP — Safari Fix Documentation

## Problem Summary

Xsolla payment UI **worked on Chrome/Edge but did not open at all on Safari.**

---

## Symptoms

- Nothing happened after pressing the Buy button (Safari only)
- Console showed:

```
HTML5 SDK USER – "Requesting Xsolla user token"
HTML5 SDK USER – "Received Xsolla user token response from portal"
[Error] IndexOutOfRangeException: Index was outside the bounds of the array.
```

- Token was received successfully but the app crashed immediately after
- No Xsolla popup or lightbox ever appeared

---

## Root Cause

### Cause 1 — Xsolla SDK Bug (main crash)

**File:** `Assets/Xsolla/Core/Browser/Internal/XsollaWebBrowserLocalizationDataProvider.cs`

When Safari is detected, Xsolla takes a different code path than Chrome:

```
Chrome/Firefox → OpenPayStationWidgetImmediately() → Inline lightbox ✅
Safari         → ConfirmAndOpenPayStationPage()    → Localization CSV → window.open ❌
```

Inside `ConfirmAndOpenPayStationPage`, localization code was called:

```csharp
// Step 1: Find locale in CSV
private static int GetRowIndex(string data, string locale)
{
    // if locale is not found in the CSV (e.g. "en-us", "ar", any unknown locale)
    return -1;  // returns -1
}

// Step 2: Get the cell value
private static string GetCellText(string data, int rowIndex, int lineIndex)
{
    var cells = ParseCsvLine(lines[lineIndex]);

    // BUG: -1 < cells.Length evaluates to TRUE!
    return rowIndex < cells.Length
        ? cells[rowIndex]  // cells[-1] → IndexOutOfRangeException CRASH 💥
        : null;
}
```

`rowIndex = -1` (locale not found in CSV), but the check `rowIndex < cells.Length` also returns `true` for negative numbers, so `cells[-1]` caused the crash.

---

### Cause 2 — Safari Popup Blocking (secondary issue)

Even if the crash were fixed, `ConfirmAndOpenPayStationPage` calls `window.open('_blank')` to open the payment page in a new tab.

**Problem:** The CrazyGames game runs inside an iframe. Safari blocks `window.open()` calls from within iframes — either due to the popup blocker or iframe sandbox restrictions.

Chrome and Firefox are never affected by this because they use the inline lightbox (an iframe overlay), not a new tab.

---

## Files Changed

### 1. `Assets/Scripts/CrazyGamesIntegration/CrazyGamesIntegration.cs`

**Method:** `StartXsollaPurchase()`

**Change:** Pass `iframeOnly = true` to `XsollaCatalog.Purchase`.

```csharp
// BEFORE: no appearance was passed
XsollaCatalog.Purchase(sku, orderStatus => { ... }, error => { ... }, onBrowseClosed: info => { ... });

// AFTER: iframeOnly = true forces the lightbox on Safari as well
var appearance = new Xsolla.Core.PlatformSpecificAppearance
{
    WebGlAppearance = new Xsolla.Core.WebGlAppearance { iframeOnly = true }
};

XsollaCatalog.Purchase(
    sku,
    orderStatus => { ... },
    error => { ... },
    onBrowseClosed: info => { ... },
    platformSpecificAppearance: appearance  // ← this was added
);
```

**Effect:** `isForcedIframeOnly = true` → Safari now uses the lightbox too, `ConfirmAndOpenPayStationPage` is never called.

---

### 2. `Assets/Xsolla/Core/Browser/Internal/XsollaWebBrowserLocalizationDataProvider.cs`

**Method:** `GetCellText()`

**Change:** Added a guard for negative `rowIndex`.

```csharp
// BEFORE (bug):
return rowIndex < cells.Length
    ? cells[rowIndex].Trim(...)   // cells[-1] crashed
    : null;

// AFTER (fixed):
return (rowIndex >= 0 && rowIndex < cells.Length)
    ? cells[rowIndex].Trim(...)   // negative index is now safely handled
    : null;
```

**Effect:** If `iframeOnly` is ever removed, the app will no longer crash even if the locale is missing from the CSV.

---

## How the Fix Works

```
iframeOnly = true is passed
        ↓
XsollaWebBrowserHandlerWebGL.OpenPayStation()
        ↓
isForcedIframeOnly = true
        ↓
if (IsBrowserSafari() && !isForcedIframeOnly)  →  FALSE (skipped)
        ↓
OpenPayStationWidgetImmediately()  →  Inline lightbox ✅
```

Safari now takes the same path as Chrome. No `window.open`, no localization CSV, no crash.

---

## Why Chrome Worked But Safari Did Not

| | Chrome / Firefox | Safari |
|---|---|---|
| Code path | `OpenPayStationWidgetImmediately` | `ConfirmAndOpenPayStationPage` |
| UI method | Inline iframe (lightbox) | `window.open('_blank')` (new tab) |
| Localization CSV | Never called | Called → crash |
| Popup blocking | Not needed | Blocked by browser inside iframe |

---

## If This Issue Comes Back

### Check 1 — Is `iframeOnly` still set?

```csharp
// CrazyGamesIntegration.cs → StartXsollaPurchase()
// This block must be present:
var appearance = new Xsolla.Core.PlatformSpecificAppearance
{
    WebGlAppearance = new Xsolla.Core.WebGlAppearance { iframeOnly = true }
};
```

If it is missing or `iframeOnly = false` → add it back.

---

### Check 2 — Is the crash appearing in the console?

If `IndexOutOfRangeException` appears again:

```csharp
// XsollaWebBrowserLocalizationDataProvider.cs → GetCellText()
// This must be present:
return (rowIndex >= 0 && rowIndex < cells.Length)
    ? cells[rowIndex].Trim(...)
    : null;
```

If only `rowIndex < cells.Length` is there (without `>= 0`) → fix it.

---

### Check 3 — Was the Xsolla SDK updated?

If the Xsolla SDK was updated, `XsollaWebBrowserLocalizationDataProvider.cs` may have been reset to its original (buggy) version.
Verify the `rowIndex >= 0` check is still present after any SDK upgrade.

---

### Check 4 — Verify the console flow

The correct flow should show:

```
[CrazyGames] [IAP 6/8] Xsolla token received
[Xsolla] OpenPayStationWidget called          ← lightbox opens
[Xsolla] Payment status event: invoice        ← user started payment
[Xsolla] Payment status event: done           ← success
```

If the token is received and then nothing happens → check for the crash.

---

## Related Files (Reference)

| File | Role |
|---|---|
| `Assets/Scripts/CrazyGamesIntegration/CrazyGamesIntegration.cs` | `PurchaseSku()` → `StartXsollaPurchase()` — main IAP flow |
| `Assets/Xsolla/Core/Browser/XsollaWebBrowser.cs` | `OpenPurchaseUI()` — routes to the correct browser handler |
| `Assets/Xsolla/Core/Browser/Internal/XsollaWebBrowserHandlerWebGL.cs` | `OpenPayStation()` — Safari vs Chrome path decision |
| `Assets/Xsolla/Core/Browser/Internal/XsollaWebBrowserLocalizationDataProvider.cs` | Safari dialog text (CSV lookup) — bug was here |
| `Assets/Xsolla/Core/Plugins/paystation.jslib` | JS bridge — lightbox open/close, CLOSE event handling |
| `Assets/Plugins/WebGLUtils.jslib` | `SimulateCanvasTouch`, `FocusGameCanvas` |
