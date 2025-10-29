# privacy-mod
a privacy control to others come or see my screen it may be switch with another tap within a sec to make own privacy mod. In this we can maintain the privacy,and hide the personal thing we doing in our pc and it make our own things to safey

import threading
import sys
import tkinter as tk
from PIL import Image, ImageDraw
import pystray
from pynput import keyboard

# Config
HOTKEY = '<ctrl>+<shift>+p'   # toggle hotkey
OVERLAY_ALPHA = 1.0          # 1.0 = fully opaque (perfect privacy); set <1.0 for translucency
OVERLAY_BG = 'black'         # overlay color
TRAY_ICON_SIZE = (64, 64)

class PrivacyOverlay:
    def __init__(self):
        self.root = None
        self.visible = False
        self._create_tray()
        self.hotkey_listener = None

    def _create_overlay(self):
        # Create a borderless fullscreen Tk window
        self.root = tk.Tk()
        self.root.attributes('-fullscreen', True)
        self.root.attributes('-topmost', True)
        # On some platforms you may need overrideredirect for no decorations
        self.root.overrideredirect(True)
        # Create a full-window canvas with background color
        self.root.configure(bg=OVERLAY_BG)
        # Set transparency/alpha (0.0..1.0). 1.0 is fully opaque.
        try:
            self.root.wm_attributes('-alpha', OVERLAY_ALPHA)
        except Exception:
            # Some window managers behave differently; ignore if unsupported
            pass

        # Bind Escape to hide
        self.root.bind("<Escape>", lambda e: self.hide())

        # A tiny hint label (optional). Comment out if you want no visible text.
        label = tk.Label(self.root, text="Privacy mode (press Ctrl+Shift+P to toggle)", fg="white", bg=OVERLAY_BG, font=("Arial", 16))
        label.pack(anchor='se', padx=20, pady=20)

        # If user clicks anywhere, hide overlay
        self.root.bind("<Button-1>", lambda e: self.hide())

    def show(self):
        if self.visible:
            return
        if not self.root:
            # create overlay UI in main thread
            self._create_overlay()

        self.visible = True
        # Show the window (must be called from the Tk mainloop thread)
        self._show_on_main_thread()

    def _show_on_main_thread(self):
        # If mainloop is not running, start it in a thread
        if not hasattr(self, '_tk_thread') or not self._tk_thread.is_alive():
            self._tk_thread = threading.Thread(target=self._tk_mainloop, daemon=True)
            self._tk_thread.start()
        else:
            # If loop already running, deiconify and lift
            self.root.deiconify()
            self.root.lift()
            self.root.focus_force()

    def _tk_mainloop(self):
        # Ensure window is on top and loop runs
        try:
            self.root.deiconify()
            self.root.lift()
            self.root.focus_force()
            self.root.mainloop()
        except tk.TclError:
            pass

    def hide(self):
        if not self.visible or not self.root:
            return
        try:
            self.root.withdraw()
        except Exception:
            pass
        self.visible = False

    def toggle(self):
        if self.visible:
            self.hide()
        else:
            self.show()

    def stop(self):
        # Cleanup: stop tray and listener, close Tk
        try:
            if self.tray:
                self.tray.stop()
        except Exception:
            pass
        try:
            if self.hotkey_listener:
                self.hotkey_listener.stop()
        except Exception:
            pass
        try:
            if self.root:
                self.root.quit()
        except Exception:
            pass
        # allow threads to finish
        sys.exit(0)

    # --- Tray icon stuff ---
    def _create_tray_icon_image(self):
        img = Image.new('RGBA', TRAY_ICON_SIZE, (0, 0, 0, 0))
        d = ImageDraw.Draw(img)
        w, h = TRAY_ICON_SIZE
        # Draw a simple eye / block icon: rectangle with a circle
        d.rectangle([0, 0, w, h], fill=(30,30,30,255))
        d.ellipse((12, 12, w-12, h-12), outline=(200,200,200,255), width=4)
        if self.visible:
            d.rectangle((w//2 - 10, h//2 - 6, w//2 + 10, h//2 + 6), fill=(200,0,0,255))
        return img

    def _on_tray_toggle(self, icon, item):
        self.toggle()
        # update icon image to reflect state
        icon.icon = self._create_tray_icon_image()

    def _on_tray_exit(self, icon, item):
        icon.stop()
        self.stop()

    def _create_tray(self):
        # Build menu
        menu = pystray.Menu(
            pystray.MenuItem('Toggle Privacy', lambda icon, item: self._on_tray_toggle(icon,item)),
            pystray.MenuItem('Exit', lambda icon, item: self._on_tray_exit(icon,item))
        )
        self.tray = pystray.Icon("privacy_overlay", self._create_tray_icon_image(), "Privacy Overlay", menu)
        # Launch tray in separate thread
        t = threading.Thread(target=self.tray.run, daemon=True)
        t.start()

    # --- Hotkey listener using pynput GlobalHotKeys ---
    def start_hotkey_listener(self):
        # Map the hotkey to toggle
        def on_activate_toggle():
            self.toggle()
            # update tray icon
            try:
                self.tray.icon = self._create_tray_icon_image()
            except Exception:
                pass

        # pynput expects a format like '<ctrl>+<shift>+p'
        try:
            self.hotkey_listener = keyboard.GlobalHotKeys({HOTKEY: on_activate_toggle})
            self.hotkey_listener.start()
        except Exception as e:
            print("Hotkey listener failed to start:", e)

def main():
    overlay = PrivacyOverlay()
    overlay.start_hotkey_listener()

    print("Privacy Overlay started.")
    print(f"Toggle with {HOTKEY} or use the tray icon.")
    print("To exit: right-click tray -> Exit or close this terminal (if allowed).")

    # Keep main thread alive
    try:
        while True:
            # Sleep in main thread; overlay & tray run in their own threads
            import time
            time.sleep(1)
    except (KeyboardInterrupt, SystemExit):
        overlay.stop()

if __name__ == '__main__':
    main()
