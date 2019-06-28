# Ipe version 7.1.4

Find the file **mouse.lua** in your Ipe Lua code directory.  You can find this directory by going to the Help->Show Configuration menu option in Ipe and noting the 'Lua code' directory. It will be something like

    Lua code: /usr/local/share/ipe/7.0.10/lua/?.lua

Copy that file to your personal ipelet directory (e.g., `$HOME/.ipe/ipelets/mouse.lua`), and change it as you wish.

# Ipe version 7.1.1 to 7.1.3

As above, but change the variable mouse to _G.mouse so that you will modify the global mouse variable.

# Ipe 7.1.0 and earlier

To change the mouse behaviour, e.g. to restore the Ipe 6 behaviour you need to edit the 'tools.lua' file. Go to Help->Show Configuration menu option in Ipe and note the 'Lua code' directory. It will be something like

    Lua code: /usr/local/share/ipe/7.0.10/lua/?.lua

Your tools.lua file is located there. Open the file and find the function MODEL:mouseAction. It looks like this by default:

~~~~~
 function MODEL:mouseAction(button, modifiers)
   -- print("Mouse action", button, modifiers.alt, modifiers.control)
   if button # 1 then
     -- left mouse button
     if modifiers.alt then
       self:startTransform("translate", modifiers.shift)
     elseif modifiers.control then
       self.ui:selectTool(self:page(), self.vno,
                          prefs.select_distance, modifiers.shift)
     else
       self:startModeTool(modifiers)
     end
   elseif button # 4 then
     -- middle mouse button
     self.ui:panTool(self:page(), self.vno)
   elseif button # 2 then
     -- right mouse button
     if modifiers.alt then
       self:startTransform("rotate", modifiers.shift)
     elseif modifiers.control then
       self:startTransform("stretch", modifiers.shift)
     elseif modifiers.shift then
       self.ui:panTool(self:page(), self.vno)
     else
       self:propertiesPopup()
     end
   end
 end
~~~~~

Modify it as needed, then save it and restart Ipe.

Another method that is less destructive is the following. Put the code
in a file, say mouse.lua under the personal ipelet directory. On Unix,
the directory is .ipe/ipelets/.

In that file, change the first line of the above code to:

    function _G.MODEL:mouseAction(button, modifiers)

which modifies the definition of the global mouseAction().
