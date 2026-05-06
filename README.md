# Xsolla IAP — Safari Fix Documentation

## Problem Summary

Xsolla payment UI **Chrome/Edge pe kaam karta tha, Safari pe bilkul nahi khulta tha.**

---

## Symptoms

- Buy button dabane ke baad kuch nahi hota (Safari)
- Console mein dikhta tha:

```
HTML5 SDK USER – "Requesting Xsolla user token"
HTML5 SDK USER – "Received Xsolla user token response from portal"
[Error] IndexOutOfRangeException: Index was outside the bounds of the array.
```

- Token successfully milta tha lekin uske baad immediately crash
- Koi Xsolla popup/lightbox kabhi nahi khulta

---

## Root Cause

### Cause 1 — Xsolla SDK Bug (main crash)

**File:** `Assets/Xsolla/Core/Browser/Internal/XsollaWebBrowserLocalizationDataProvider.cs`

Jab browser Safari detect hota hai, Xsolla ek alag code path leta hai:

```
Chrome/Firefox → OpenPayStationWidgetImmediately() → Inline lightbox ✅
Safari         → ConfirmAndOpenPayStationPage()    → Localization CSV → window.open ❌
```

`ConfirmAndOpenPayStationPage` ke andar localization code call hota tha:

```csharp
// Step 1: Locale dhundo CSV mein
private static int GetRowIndex(string data, string locale)
{
    // agar locale CSV mein nahi mila (e.g. "en-us", "ar", koi bhi unknown locale)
    return -1;  // -1 return karta tha
}

// Step 2: Cell value lo
private static string GetCellText(string data, int rowIndex, int lineIndex)
{
    var cells = ParseCsvLine(lines[lineIndex]);

    // BUG: -1 < cells.Length = TRUE hota hai!
    return rowIndex < cells.Length
        ? cells[rowIndex]  // cells[-1] → IndexOutOfRangeException CRASH 💥
        : null;
}
```

`rowIndex = -1` (locale not found), check `rowIndex < cells.Length` negative ke liye bhi `true` deta tha, `cells[-1]` = crash.

---

### Cause 2 — Safari Popup Blocking (secondary issue)

Even agar crash fix ho jata, `ConfirmAndOpenPayStationPage` andar `window.open('_blank')` call karta hai.

**Problem:** CrazyGames game ek iframe ke andar run karta hai. Safari us iframe se `window.open()` block karta hai — popup blocker ya sandbox restriction ki wajah se.

Chrome/Firefox mein yeh kabhi nahi hota kyunki wo lightbox (inline iframe) use karte hain, new tab nahi.

---

## Files Changed

### 1. `Assets/Scripts/CrazyGamesIntegration/CrazyGamesIntegration.cs`

**Method:** `StartXsollaPurchase()`

**Change:** `iframeOnly = true` pass kiya `XsollaCatalog.Purchase` ko.

```csharp
// BEFORE: koi appearance pass nahi hoti thi
XsollaCatalog.Purchase(sku, orderStatus => { ... }, error => { ... }, onBrowseClosed: info => { ... });

// AFTER: iframeOnly = true force karta hai lightbox Safari pe bhi
var appearance = new Xsolla.Core.PlatformSpecificAppearance
{
    WebGlAppearance = new Xsolla.Core.WebGlAppearance { iframeOnly = true }
};

XsollaCatalog.Purchase(
    sku,
    orderStatus => { ... },
    error => { ... },
    onBrowseClosed: info => { ... },
    platformSpecificAppearance: appearance  // ← yeh add kiya
);
```

**Effect:** `isForcedIframeOnly = true` → Safari bhi lightbox use karta hai, `ConfirmAndOpenPayStationPage` kabhi nahi chalta.

---

### 2. `Assets/Xsolla/Core/Browser/Internal/XsollaWebBrowserLocalizationDataProvider.cs`

**Method:** `GetCellText()`

**Change:** Negative `rowIndex` guard add kiya.

```csharp
// BEFORE (bug):
return rowIndex < cells.Length
    ? cells[rowIndex].Trim(...)   // cells[-1] crash karta tha
    : null;

// AFTER (fixed):
return (rowIndex >= 0 && rowIndex < cells.Length)
    ? cells[rowIndex].Trim(...)   // negative index safely handle hota hai
    : null;
```

**Effect:** Agar kabhi `iframeOnly` hata diya jaye, phir bhi crash nahi hoga.

---

## How the Fix Works

```
iframeOnly = true pass kiya
        ↓
XsollaWebBrowserHandlerWebGL.OpenPayStation()
        ↓
isForcedIframeOnly = true
        ↓
if (IsBrowserSafari() && !isForcedIframeOnly)  →  FALSE (skip)
        ↓
OpenPayStationWidgetImmediately()  →  Inline lightbox ✅
```

Safari ab Chrome ki tarah same path leta hai. Koi `window.open`, koi localization CSV, koi crash nahi.

---

## Why Chrome Worked But Safari Didn't

| | Chrome/Firefox | Safari |
|---|---|---|
| Code path | `OpenPayStationWidgetImmediately` | `ConfirmAndOpenPayStationPage` |
| UI method | Inline iframe (lightbox) | `window.open('_blank')` |
| Localization CSV | Never called | Called → crash |
| Popup blocking | Not needed | Blocked by browser |

---

## If This Issue Comes Back

### Check 1 — `iframeOnly` still set?

```csharp
// CrazyGamesIntegration.cs → StartXsollaPurchase()
// Yeh block hona chahiye:
var appearance = new Xsolla.Core.PlatformSpecificAppearance
{
    WebGlAppearance = new Xsolla.Core.WebGlAppearance { iframeOnly = true }
};
```

Agar yeh nahi hai ya `iframeOnly = false` hai → add/fix karo.

### Check 2 — Crash console mein?

Agar `IndexOutOfRangeException` phir aaye:

```csharp
// XsollaWebBrowserLocalizationDataProvider.cs → GetCellText()
// Yeh hona chahiye:
return (rowIndex >= 0 && rowIndex < cells.Length)
    ? cells[rowIndex].Trim(...)
    : null;
```

Agar sirf `rowIndex < cells.Length` hai (bina `>= 0` ke) → fix karo.

### Check 3 — Xsolla SDK update kiya?

Agar Xsolla SDK update kiya to `XsollaWebBrowserLocalizationDataProvider.cs` reset ho sakta hai.
Dobara `rowIndex >= 0` check verify karo.

### Check 4 — Console flow verify karo

Sahi flow yeh dikhna chahiye:

```
[CrazyGames] [IAP 6/8] Xsolla token received
[Xsolla] OpenPayStationWidget called          ← lightbox open
[Xsolla] Payment status event: invoice        ← user ne payment start ki
[Xsolla] Payment status event: done           ← success
```

Agar token mile aur phir kuch nahi → crash check karo.

---

## Related Files (Reference)

| File | Role |
|---|---|
| `Assets/Scripts/CrazyGamesIntegration/CrazyGamesIntegration.cs` | `PurchaseSku()` → `StartXsollaPurchase()` — main IAP flow |
| `Assets/Xsolla/Core/Browser/XsollaWebBrowser.cs` | `OpenPurchaseUI()` — browser router |
| `Assets/Xsolla/Core/Browser/Internal/XsollaWebBrowserHandlerWebGL.cs` | `OpenPayStation()` — Safari vs Chrome path decision |
| `Assets/Xsolla/Core/Browser/Internal/XsollaWebBrowserLocalizationDataProvider.cs` | Safari dialog text (CSV lookup) — bug was here |
| `Assets/Xsolla/Core/Plugins/paystation.jslib` | JS bridge — lightbox open/close, CLOSE event |
| `Assets/Plugins/WebGLUtils.jslib` | `SimulateCanvasTouch`, `FocusGameCanvas` |

---
