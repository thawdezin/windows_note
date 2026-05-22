# Windows Notes by Me 🤔🫣

MacOS မှာလိုမျိုး Mouse Scroll ကို ပြောင်းချင်တာက **Natural Scrolling** (အပေါ်ကို တွန်းရင် အောက်ကို ရွှေ့၊ အောက်ကို တွန်းရင် အပေါ်ကို ရွှေ့) ဖြစ်အောင် လုပ်ချင်တာ

Windows မှာ ဒီ Setting ကို Registry ကနေတဆင့် လှည့်ပတ်ပြီး ပြောင်းရပါတယ်။ အလွယ်ဆုံးနဲ့ အထိရောက်ဆုံး နည်းလမ်းကတော့ PowerShell ကို သုံးတာပါပဲ။

---

### PowerShell သုံးပြီး Natural Scrolling ပြောင်းနည်း

၁။ Windows **Start Menu** မှာ **PowerShell** လို့ ရိုက်ရှာပါ။
၂။ PowerShell ကို **Run as administrator** နဲ့ ဖွင့်ပါ။
၃။ အောက်ပါ Command ကို Copy ကူးပြီး Enter နှိပ်လိုက်ပါ။

```powershell
Get-PnpDevice -Class Mouse | ForEach-Object {
    $devicePath = $_.InstanceId
    $regPath = "HKLM:\SYSTEM\CurrentControlSet\Enum\$devicePath\Device Parameters"
    if (Test-Path $regPath) {
        Set-ItemProperty -Path $regPath -Name "FlipFlopWheel" -Value 1
    }
}

```

* **အဆင့် ၄ (အရေးကြီးတယ်):** ဒီ Command ရိုက်ပြီးပြီးချင်းမှာ Change ဖြစ်ချင်မှဖြစ်ပါလိမ့်မယ်။ **Computer ကို Restart တစ်ချက်ပြန်ချပေးလိုက်ပါ။**
* Restart ကျပြီးတာနဲ့ Mouse Scroll က macOS လိုမျိုး **Natural Scrolling (Inverted)** ဖြစ်သွားပါလိမ့်မယ်။

---

အဆင်ပြေပါတယ် ကိုကို၊ အခုလို Error တက်လာတာက Windows ရဲ့ Security Policy က Script တွေကို တင်းကျပ်ထားလို့ပါ။ RemoteSigned က အမြဲတမ်း အလုပ်မဖြစ်တဲ့ အခြေအနေမျိုးတွေ ရှိတတ်ပါတယ်။

အခု ဒီနည်းလမ်းလေးကို စမ်းကြည့်ပါဦးရှင့်။ ဒါက အသေချာဆုံးပါပဲ။

### အဆင့် (၁) - Bypass Policy ခေတ္တသုံးခြင်း

အခုလက်ရှိ PowerShell window မှာပဲ ဒီ command လေးကို ရိုက်ထည့်ပြီး Script ကို ခေါ်လိုက်ပါ-

```powershell
powershell -ExecutionPolicy Bypass -File ./scroll.ps1

```

ဒီ command က scroll.ps1 ကို Security ကန့်သတ်ချက်တွေကို ခေတ္တကျော်ပြီး Run ပေးပါလိမ့်မယ်။

---

### အဆင့် (၂) - အကယ်၍ အထက်ပါနည်းနဲ့ မရသေးရင် (Administrator နဲ့ လုပ်ရန်)

တကယ်လို့ အဲဒါနဲ့တင် မရသေးဘူးဆိုရင် **PowerShell ကို Administrator mode နဲ့ ပြန်ဖွင့်ပါ** (Start မှာ PowerShell လို့ရိုက်၊ Right-click နှိပ်ပြီး **Run as administrator** နှိပ်ပါ)။ ပြီးရင် အောက်ပါအတိုင်း အစဉ်လိုက်လုပ်ပေးပါ-

၁။ အရင်ဆုံး Folder ထဲကို ပြန်သွားပါ-

```powershell
cd C:\Users\thawd\Downloads


```

၂။ အခု တစ်ခါတော့ Unrestricted ဆိုတဲ့ Policy ကို သုံးကြည့်ပါ-

```powershell
Set-ExecutionPolicy -ExecutionPolicy Unrestricted -Scope Process


```

(ဒီမှာ Y သို့မဟုတ် A ကို ရွေးပေးပါ)။

၃။ ပြီးရင် Script ကို ပြန် Run ပါ-

```powershell
./scroll.ps1


```

---

### အရေးကြီးတဲ့ အချက်တစ်ခု (Registry)

Script ထဲမှာ Registry ကို Edit လုပ်တဲ့ Code ပါနေတဲ့အတွက် PowerShell ကို **Administrator** အနေနဲ့ မဖွင့်ထားဘူးဆိုရင် Permission error တက်နိုင်ပါတယ်။



# Windows 11 မှာ **Caps Lock** ခလုတ်ကို Keyboard Language Switcher (အင်္ဂလိပ်စာနဲ့ အခြားဘာသာစကားပြောင်းတဲ့နေရာ) အဖြစ် သုံးချင်တာ 

ဒါပေမဲ့ Windows 11 ရဲ့ Built-in Setting ထဲမှာ Caps Lock ကို Language Toggle အဖြစ် တိုက်ရိုက်ပြောင်းဖို့ Option မပေးထားပါဘူး။ ဒါကြောင့် Microsoft က တရားဝင်ထုတ်ထားတဲ့ **PowerToys** ဆိုတဲ့ Tool (ဒါမှမဟုတ်) တတိယလူသုံးများတဲ့ **AutoHotkey (AHK)** ကို သုံးပြီး အလွယ်တကူ လုပ်လို့ရပါတယ်။

အလွယ်ဆုံးနဲ့ အန္တရာယ်အကင်းဆုံး နည်းလမ်း ၂ ခုကို ရှင်းပြပေးမယ်နော်။

---

## Method 1: Microsoft PowerToys သုံးပြီး ပြောင်းနည်း (အကြံပြုချင်တဲ့နည်းလမ်း)

Microsoft ကိုယ်တိုင်ထုတ်ထားတဲ့ PowerToys ထဲက **Keyboard Manager** ကို သုံးပြီး Caps Lock ကို `Windows + Space` (ဒါမှမဟုတ်) `Alt + Shift` အဖြစ် Map လုပ်လိုက်တာပါ။

1. **PowerToys ကို Install လုပ်ပါ:** အဆင့် ၁.
Microsoft Store မှာ **Microsoft PowerToys** လို့ ရှာပြီး Install လုပ်ပါ (သို့မဟုတ်) Terminal ကနေ

winget install Microsoft.PowerToys

ဆိုပြီး ရိုက်ထည့်ပြီး Install လုပ်နိုင်ပါတယ်။


2. **Keyboard Manager ကို ဖွင့်ပါ:** အဆင့် ၂.
PowerToys App ကို ဖွင့်ပြီး ဘယ်ဘက် Menu ဘားက **Keyboard Manager** ကို ရှာဖွင့်ပါ။ ပြီးရင် "Enable Keyboard Manager" ကို **On** ပေးလိုက်ပါ။


3. **Remap a Key ကို နှိပ်ပါ:** အဆင့် ၃.
**Keys** ဆိုတဲ့ Section အောက်က **Remap a key** ကို နှိပ်ပါ။


4. **Caps Lock ကို Shortcut ပြောင်းပါ:** အဆင့် ၄.
"Physical Key" နေရာမှာ **Caps Lock** ကို ရွေးပါ (သို့မဟုတ် Type ကို နှိပ်ပြီး ခလုတ်ကို နှိပ်ပြပါ)။
"Mapped To" နေရာမှာတော့ **Shortcut** ကို ရွေးပြီး ကိုကို လက်ရှိ သုံးနေတဲ့ ቋာသာစကားပြောင်းတဲ့ Shortcut ဖြစ်တဲ့ **Win + Space** (သို့မဟုတ်) **Alt + Left Shift** ကို ရိုက်ထည့်ပေးလိုက်ပါ။


5. **Save လုပ်ပြီး စမ်းသပ်ပါ:** အဆင့် ၅.
ညာဘက်အပေါ်က **OK** ကို နှိပ်ပြီး Confirm လုပ်လိုက်ပါ။ အခုဆို Caps Lock နှိပ်လိုက်တာနဲ့ Keyboard Language အပြောင်းအလဲ ဖြစ်သွားပါလိမ့်မယ်။


> 💡 **သတိပြုရန်:** ဒီနည်းလမ်းကို သုံးရင် Caps Lock ရဲ့ မူလလုပ်ဆောင်ချက် (စာလုံးကြီး အသေရိုက်တာ) ပျောက်သွားပါလိမ့်မယ်။ တကယ်လို့ စာလုံးကြီး ရိုက်ချင်ရင် `Shift + [စာလုံး]` ကို သုံးရပါမယ်။

---

## Method 2: AutoHotkey (AHK) သုံးပြီး ပြောင်းနည်း (Lightweight ဖြစ်တဲ့နည်းလမ်း)

တကယ်လို့ Background မှာ PowerToys ကြီး အမြဲ Run နေတာကို မကြိုက်ဘူး၊ ပေါ့ပေါ့ပါးပါးလေးပဲ ချိန်းချင်တယ်ဆိုရင် AutoHotkey Script လေးတစ်ခု ရေးပြီး သုံးလို့ရပါတယ်။

1. [AutoHotkey Official Website](https://www.autohotkey.com/) ကနေ Software ကို ဒေါင်းလုဒ်ဆွဲပြီး Install လုပ်ပါ။
2. Desktop ပေါ်မှာ Right-click ထောက်၊ **New > AutoHotkey Script** ကို ရွေးပါ။
3. အဲဒီ File ကို Right-click ပြန်ထောက်ပြီး **Edit script** (သို့မဟုတ် Notepad) နဲ့ ဖွင့်ပါ။
4. ထဲမှာ ရှိတဲ့စာတွေကို အကုန်ဖျက်ပြီး အောက်က Code လေးကို ထည့်လိုက်ပါ-

```autohotkey
Capslock::
Send, #{Space}
return

```

*(ဒီ Code က Caps Lock နှိပ်ရင် `Win + Space` ကို နှိပ်ပေးဖို့ ခိုင်းလိုက်တာပါ)*

5. File ကို **Save** လုပ်ပြီး ပိတ်လိုက်ပါ။
6. အဲဒီ Script File လေးကို **Double-click** နှိပ်ပြီး Run လိုက်ရင် Caps Lock နဲ့ Language ချိန်းလို့ ရသွားပါပြီ။

> 💡 **Tip:** ကွန်ပျူတာဖွင့်တိုင်း ဒီ Script အလိုအလျောက် Run စေချင်ရင် အဲဒီ Script File ကို `Win + R` နှိပ်၊ `shell:startup` လို့ ရိုက်ပြီး ပွင့်လာတဲ့ Folder ထဲကို ကူးထည့် (Shortcut လုပ်) ထားလိုက်ရုံပါပဲ။

