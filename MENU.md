# Menu
Getting an idea of the navigation through the menu

### 000:
Splashscreen -> 001

### 001:
Login -> 002

Display OwnerInfo -> 003
                        
### 002:
PasswordEntry 0 -> 005*

PasswordEntry 1 -> 005*

PasswordEntry 2 -> 005*

Settings -> 004

New PasswordEntry -> 006                        

### 003:
OwnerInfo line 1

OwnerInfo line 2

OwnerInfo line 3

### 004:
Change login -> 007

Change OwnerInfo -> 008

Change color -> 009

Show battery state -> 010

Show about -> 011

### 005:

### 006:

### 007:
Change login password ->

Show login master code ->

### 008:

### 009:

### 010:

### 011:

* OwnerInfo can be free selected 3 x 16 characters.


# Example states

# Some example code

`using System;
using System.Collections.Generic;

namespace ConsoleApp8
{
    class Program
    {
        static void Main(string[] args)
        {
            List<Menu> menus = new List<Menu>();
            menus.Add(new Menu(null, "Settings", new List<Menu>() {
                new Menu(menus, "Reset Password"),
                new Menu(menus, "Auto shutdown (seconds)"),
                new Menu(menus, "Default view (Main, Passwords)") }
            ));                            

            menus.Add(new Menu(null, "Passwords"));
            

            int selectionIndex = 0;
            while (true)
            {
                switch (Console.ReadKey().Key)
                {
                    case ConsoleKey.Escape:
                        return;
                    case ConsoleKey.UpArrow:
                        if (selectionIndex > 0)
                            selectionIndex--;
                        break;
                    case ConsoleKey.DownArrow:
                        if (selectionIndex < menus.Count - 1)
                            selectionIndex++;
                        break;
                    case ConsoleKey.RightArrow:
                        if (menus[selectionIndex].SubMenus != null)
                        {
                            selectionIndex = 0;
                            menus = menus[selectionIndex].SubMenus;
                        }
                        break;
                    case ConsoleKey.LeftArrow:
                        if (menus[selectionIndex].Parent != null)
                        {
                            selectionIndex = 0;
                            menus = menus[selectionIndex].Parent;
                        }
                        break;
                    default:
                        break;

                }

                PrintMenus(menus, selectionIndex);
            }
        }

        private static void PrintMenus(List<Menu> menus, int index)
        {
            ConsoleOutput cs = new ConsoleOutput();
            cs.WriteLines(menus, index);
        }
    }
}
`