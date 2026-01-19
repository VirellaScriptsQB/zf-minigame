=========================================================
✨ Example Resource Using zf-ui (Full Minimal Example)
=========================================================

This is a complete minimal example showing how to use **zf-ui** exports from
another resource.

zf-ui provides:
✅ Notify (toast notifications)
✅ Confirm (yes/no dialog that returns boolean)
✅ Input (form dialog that returns values)

---------------------------------------------------------
📦 Create a new resource: zf-example
---------------------------------------------------------

Folder layout:
zf-example/
  fxmanifest.lua
  client/
    main.lua

---------------------------------------------------------
📄 fxmanifest.lua
---------------------------------------------------------

fx_version 'cerulean'
game 'gta5'
lua54 'yes'

name 'zf-example'
author 'You'
description 'Example showing how to use zf-ui'
version '1.0.0'

dependencies {
  'zf-core',
  'zf-ui'
}

client_scripts {
  'client/main.lua'
}

---------------------------------------------------------
📄 client/main.lua
---------------------------------------------------------

RegisterCommand('zftestnotify', function()
  exports['zf-ui']:Notify({
    title = 'ZF Example',
    message = 'This is a toast from another script.',
    type = 'success'
  })
end)

RegisterCommand('zftestconfirm', function()
  CreateThread(function()
    local ok = exports['zf-ui']:Confirm({
      title = 'Confirm Test',
      message = 'Do you want to run this action?',
      confirmLabel = 'Run',
      cancelLabel = 'Cancel'
    })

    if ok then
      exports['zf-ui']:Notify({ title = 'ZF Example', message = 'Action confirmed!', type = 'success' })
    else
      exports['zf-ui']:Notify({ title = 'ZF Example', message = 'Action cancelled!', type = 'warning' })
    end
  end)
end)

RegisterCommand('zftestinput', function()
  CreateThread(function()
    local res = exports['zf-ui']:Input({
      title = 'Input Test',
      fields = {
        { type = 'input', label = 'Reason', required = true, placeholder = 'Type reason...' },
        { type = 'number', label = 'Amount', required = false, placeholder = 'Optional' }
      }
    })

    if not res then
      exports['zf-ui']:Notify({ title = 'ZF Example', message = 'Input cancelled', type = 'warning' })
      return
    end

    local reason = res[1]
    local amount = tonumber(res[2]) or 0

    exports['zf-ui']:Notify({
      title = 'ZF Example',
      message = ('Saved: %s | Amount: %d'):format(reason, amount),
      type = 'success'
    })
  end)
end)

---------------------------------------------------------
✅ Ensure it
---------------------------------------------------------

Add this to your server.cfg:

ensure zf-example

Recommended order (important):
ensure zf-core
ensure zf-ui
ensure zf-example

---------------------------------------------------------
🎮 Use (Commands)
---------------------------------------------------------

/zftestnotify   → Shows a success toast
/zftestconfirm  → Opens a confirm dialog, then notifies result
/zftestinput    → Opens an input form, then shows saved values

---------------------------------------------------------
⭐ Best Practices
---------------------------------------------------------
✅ Keep all UI calls in CLIENT scripts.
⚠️ Use Confirm for anything destructive (deleting data, charging money, removing items).
✅ Use Notify for feedback after every action (success/failure).
🎨 Keep your UI consistent by using zf-ui in every ZF resource instead of mixing UI systems.
🔒 Always validate important actions server-side (money/items/permissions).

---------------------------------------------------------
🧠 Pro Tips (So You Don’t Get Weird Issues)
---------------------------------------------------------
• Wrap Confirm/Input calls in CreateThread(...)
  - This prevents blocking your script flow and avoids “hang” behavior.

• Don’t call UI exports from the server.
  - Server should trigger a client event, then the client calls zf-ui.

Example pattern (server -> client -> zf-ui):
server.lua:
  TriggerClientEvent('zf-example:client:notify', source, 'Hello!', 'info')

client.lua:
  RegisterNetEvent('zf-example:client:notify', function(msg, typ)
    exports['zf-ui']:Notify({ title = 'Server', message = msg, type = typ or 'info' })
  end)

---------------------------------------------------------
🛠️ Troubleshooting
---------------------------------------------------------

❌ UI doesn’t show
✅ Ensure zf-ui is started:
   ensure zf-ui
✅ Check F8 console for NUI errors.
✅ Confirm ui_page and files exist and paths match.

❌ Confirm/Input hangs or doesn’t return
✅ Make sure you’re using CreateThread(function() ... end) around calls if you’re doing long logic.
✅ Confirm you’re running the latest fixed web/app.js and web/style.css.
✅ Check for NUI focus conflicts with other UI resources.

---------------------------------------------------------
📜 License / Credits
---------------------------------------------------------
ZF UI by your ZF ecosystem. Customize freely for your server branding. ✨
