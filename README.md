# Business-Tycoon

import tkinter as tk
from tkinter import ttk, messagebox
import json
import random
import os
import time
import copy


# Business Tycoon — polished dark interface
BG = "#111827"
PANEL = "#1F2937"
PANEL_ALT = "#273449"
GOLD = "#F5C451"
GREEN = "#2E8B66"
GREEN_HOVER = "#38A779"
RED = "#D15B64"
WHITE = "#F3F4F6"
GREY = "#9CA3AF"
MUTED = "#6B7280"
BORDER = "#374151"
SAVE_FILE = "business_tycoon_save.json"


money = 100
money_per_click = 10
income_per_second = 0
total_earned = 0
current_level = 1
clicks = 0
bonus_multiplier = 1
bonus_end_time = 0
buy_quantity = 1


business_levels = [
    (0, "Startup"),
    (1000, "Small Business"),
    (10000, "Growing Company"),
    (100000, "Established Company"),
    (1000000, "Business Empire"),
    (5000000, "Market Leader"),
    (25000000, "Industry Titan"),
    (100000000, "Global Corporation"),
    (500000000, "Worldwide Conglomerate"),
    (2500000000, "Legendary Enterprise"),
    (10000000000, "Business Dynasty"),
]


upgrades = {
    "equipment": {
        "name": "Better Equipment",
        "cost": 100,
        "increase": 5,
        "type": "click",
        "owned": 0,
    },
    "marketing": {
        "name": "Marketing",
        "cost": 250,
        "increase": 10,
        "type": "click",
        "owned": 0,
    },
    "premium": {
        "name": "Premium Tools",
        "cost": 500,
        "increase": 25,
        "type": "click",
        "owned": 0,
    },
    "sales_team": {
        "name": "Sales Team",
        "cost": 1200,
        "increase": 50,
        "type": "click",
        "owned": 0,
    },
    "automation_kit": {
        "name": "Automation Kit",
        "cost": 5000,
        "increase": 125,
        "type": "click",
        "owned": 0,
    },
    "executive_training": {
        "name": "Executive Training",
        "cost": 20000,
        "increase": 300,
        "type": "click",
        "owned": 0,
    },
    "consulting_team": {
        "name": "Consulting Team",
        "cost": 75000,
        "increase": 750,
        "type": "click",
        "owned": 0,
    },
    "innovation_lab": {
        "name": "Innovation Lab",
        "cost": 300000,
        "increase": 2000,
        "type": "click",
        "owned": 0,
    },
    "global_brand": {
        "name": "Global Brand",
        "cost": 1500000,
        "increase": 7500,
        "type": "click",
        "owned": 0,
    },
    "employee": {
        "name": "Employee",
        "cost": 500,
        "increase": 10,
        "type": "auto",
        "owned": 0,
    },
    "office": {
        "name": "Small Office",
        "cost": 2000,
        "increase": 25,
        "type": "auto",
        "owned": 0,
    },
    "large_office": {
        "name": "Large Office",
        "cost": 10000,
        "increase": 100,
        "type": "auto",
        "owned": 0,
    },
    "factory": {
        "name": "Factory",
        "cost": 50000,
        "increase": 500,
        "type": "auto",
        "owned": 0,
    },
    "distribution_center": {
        "name": "Distribution Center",
        "cost": 100000,
        "increase": 1500,
        "type": "auto",
        "owned": 0,
    },
    "corporate_hq": {
        "name": "Corporate HQ",
        "cost": 500000,
        "increase": 5000,
        "type": "auto",
        "owned": 0,
    },
    "global_network": {
        "name": "Global Network",
        "cost": 2500000,
        "increase": 20000,
        "type": "auto",
        "owned": 0,
    },
    "regional_hubs": {
        "name": "Regional Hubs",
        "cost": 10000000,
        "increase": 75000,
        "type": "auto",
        "owned": 0,
    },
    "cloud_platform": {
        "name": "Cloud Platform",
        "cost": 50000000,
        "increase": 250000,
        "type": "auto",
        "owned": 0,
    },
    "worldwide_operations": {
        "name": "Worldwide Operations",
        "cost": 250000000,
        "increase": 1000000,
        "type": "auto",
        "owned": 0,
    },
}
INITIAL_UPGRADES = copy.deepcopy(upgrades)


def button_hover(button, normal, hover):
    button.bind(
        "<Enter>",
        lambda _event: button.configure(bg=hover),
    )
    button.bind(
        "<Leave>",
        lambda _event: button.configure(bg=normal()),
    )


def update_button_style(button, ready):
    normal = GREEN if ready else "#303B4C"
    hover = GREEN_HOVER if ready else "#3B485A"

    button.configure(
        bg=normal,
        fg=WHITE,
        activebackground=hover,
        activeforeground=WHITE,
    )

    button_hover(
        button,
        lambda: (
            GREEN
            if money >= upgrades[
                next(
                    key
                    for key, shop_button in shop_buttons.items()
                    if shop_button is button
                )
            ]["cost"]
            else "#303B4C"
        ),
        hover,
    )


def calculate_level():
    global current_level

    new_level = 1

    for index, (required, _name) in enumerate(business_levels):
        if total_earned >= required:
            new_level = index + 1

    if new_level > current_level:
        current_level = new_level
        show_message("BUSINESS LEVEL UP!", GOLD)

    current_level = new_level


def update_dashboard():
    money_label.config(
        text=f"£{money:,.0f}"
    )
    click_label.config(
        text=f"£{money_per_click:,} per click"
    )
    income_label.config(
        text=f"£{income_per_second:,} per second"
    )
    total_label.config(
        text=f"Lifetime earnings   £{total_earned:,.0f}"
    )
    clicks_label.config(
        text=f"Work clicks   {clicks:,}"
    )
    level_label.config(
        text=(
            f"LEVEL {current_level}  ·  "
            f"{business_levels[current_level - 1][1]}"
        )
    )

    if current_level == len(business_levels):
        progress["value"] = 100
        progress_text.config(text="MAX LEVEL REACHED")
    else:
        current_required = business_levels[current_level - 1][0]
        next_required = business_levels[current_level][0]

        progress["value"] = (
            (total_earned - current_required)
            / (next_required - current_required)
        ) * 100

        progress_text.config(
            text=f"£{total_earned:,.0f}  /  £{next_required:,}"
        )

    update_shop()


def show_message(text, colour=WHITE):
    message_label.config(
        text=text,
        fg=colour,
    )


def work():
    global money, total_earned, clicks

    earned = money_per_click * bonus_multiplier
    money += earned
    total_earned += earned
    clicks += 1

    calculate_level()
    update_dashboard()


def buy_upgrade(item_id):
    global money, money_per_click, income_per_second

    item = upgrades[item_id]
    purchased = 0

    while purchased < buy_quantity and money >= item["cost"]:
        money -= item["cost"]

        if item["type"] == "click":
            money_per_click += item["increase"]
        else:
            income_per_second += item["increase"]

        item["owned"] += 1
        item["cost"] = max(
            item["cost"] + 1,
            round(item["cost"] * 1.10),
        )
        purchased += 1

    if purchased == 0:
        show_message(
            "Not enough money for this upgrade.",
            RED,
        )
        return

    show_message(
        f"Bought {purchased} × {item['name']}",
        GREEN_HOVER,
    )
    update_dashboard()


def set_buy_quantity(quantity):
    global buy_quantity

    buy_quantity = quantity
    buy_one_button.config(bg="#303B4C")
    buy_ten_button.config(bg="#303B4C")
    buy_hundred_button.config(bg="#303B4C")

    selected_buttons = {
        1: buy_one_button,
        10: buy_ten_button,
        100: buy_hundred_button,
    }
    selected_buttons[quantity].config(bg=GREEN)
    update_shop()


def update_shop():
    for key, button in shop_buttons.items():
        item = upgrades[key]
        unit = "click" if item["type"] == "click" else "sec"
        accent = "#284D61" if item["type"] == "click" else "#493B67"
        accent_hover = "#32627B" if item["type"] == "click" else "#5B4A80"

        batch_cost = 0
        next_cost = item["cost"]
        for _ in range(buy_quantity):
            batch_cost += next_cost
            next_cost = max(
                next_cost + 1,
                round(next_cost * 1.10),
            )
        can_afford_batch = money >= batch_cost

        button.config(
            text=(
                f"{item['name']}   ·   OWNED {item['owned']}\n"
                f"{buy_quantity}× total: £{batch_cost:,}     "
                f"+£{item['increase']}/{unit} each"
            )
        )

        normal = accent if can_afford_batch else "#303B4C"
        button.config(bg=normal)
        button.configure(
            activebackground=accent_hover if can_afford_batch else "#303B4C",
        )


def automatic_income():
    global money, total_earned

    earned = income_per_second * bonus_multiplier
    money += earned
    total_earned += earned

    calculate_level()
    update_dashboard()

    window.after(
        1000,
        automatic_income,
    )


def random_bonus():
    if random.randint(1, 5) == 1:
        bonus_button.pack(
            pady=(4, 12)
        )
        window.after(
            8000,
            bonus_button.pack_forget,
        )

    window.after(
        20000,
        random_bonus,
    )


def activate_bonus():
    global bonus_multiplier, bonus_end_time

    bonus_multiplier = 2
    bonus_end_time = time.time() + 15
    bonus_button.pack_forget()

    show_message(
        "DOUBLE INCOME  ·  15 SECONDS",
        GOLD,
    )
    window.after(
        15000,
        end_bonus,
    )


def end_bonus():
    global bonus_multiplier

    if time.time() >= bonus_end_time:
        bonus_multiplier = 1
        show_message(
            "Bonus ended. Keep building!",
            GREY,
        )


def save_game():
    data = {
        "money": money,
        "money_per_click": money_per_click,
        "income_per_second": income_per_second,
        "total_earned": total_earned,
        "current_level": current_level,
        "clicks": clicks,
        "upgrades": upgrades,
    }

    try:
        with open(
            SAVE_FILE,
            "w",
            encoding="utf-8",
        ) as file:
            json.dump(
                data,
                file,
                indent=4,
            )

        show_message(
            "Progress saved successfully.",
            GREEN_HOVER,
        )
    except OSError:
        show_message(
            "Could not save progress.",
            RED,
        )


def load_game():
    global money
    global money_per_click
    global income_per_second
    global total_earned
    global current_level
    global clicks
    global upgrades

    if not os.path.exists(SAVE_FILE):
        return

    try:
        with open(
            SAVE_FILE,
            "r",
            encoding="utf-8",
        ) as file:
            data = json.load(file)

        money = data["money"]
        money_per_click = data["money_per_click"]
        income_per_second = data["income_per_second"]
        total_earned = data["total_earned"]
        current_level = data["current_level"]
        clicks = data["clicks"]
        # Keep upgrades added in newer versions of the game, while restoring
        # saved costs and owned counts for upgrades already in the save file.
        saved_upgrades = data.get("upgrades", {})
        for upgrade_id, saved_item in saved_upgrades.items():
            if upgrade_id in upgrades:
                upgrades[upgrade_id].update(saved_item)

        calculate_level()
        update_dashboard()
        show_message(
            "Saved progress loaded.",
            GREEN_HOVER,
        )
    except (OSError, ValueError, KeyError, TypeError):
        show_message(
            "Could not load save file.",
            RED,
        )


def on_close():
    save_game()
    window.destroy()


def restart_game():
    global money
    global money_per_click
    global income_per_second
    global total_earned
    global current_level
    global clicks
    global bonus_multiplier
    global bonus_end_time
    global buy_quantity
    global upgrades

    if not messagebox.askyesno(
        "Restart game",
        "Restart from the beginning and erase the saved progress?",
    ):
        return

    money = 100
    money_per_click = 10
    income_per_second = 0
    total_earned = 0
    current_level = 1
    clicks = 0
    bonus_multiplier = 1
    bonus_end_time = 0
    buy_quantity = 1
    upgrades = copy.deepcopy(INITIAL_UPGRADES)

    try:
        if os.path.exists(SAVE_FILE):
            os.remove(SAVE_FILE)
    except OSError:
        show_message(
            "Game reset, but the old save could not be removed.",
            RED,
        )

    set_buy_quantity(1)
    calculate_level()
    update_dashboard()
    show_message(
        "Game restarted. Build your business empire!",
        GREEN_HOVER,
    )


# Create the main window
window = tk.Tk()
window.title("Business Tycoon")
window.geometry("1200x700")
window.minsize(950, 600)
window.configure(bg=BG)
window.protocol(
    "WM_DELETE_WINDOW",
    on_close,
)


# Configure the progress bar style
style = ttk.Style()
style.theme_use("clam")
style.configure(
    "TProgressbar",
    troughcolor="#111827",
    background=GOLD,
    bordercolor="#111827",
    lightcolor=GOLD,
    darkcolor=GOLD,
    thickness=9,
)


# Main layout frames
left_frame = tk.Frame(
    window,
    bg=BG,
    width=350,
    padx=28,
)
left_frame.pack(
    side="left",
    fill="both",
    expand=True,
)

middle_frame = tk.Frame(
    window,
    bg=PANEL,
    width=350,
    padx=25,
    highlightthickness=1,
    highlightbackground=BORDER,
)
middle_frame.pack(
    side="left",
    fill="both",
    expand=True,
)

right_frame = tk.Frame(
    window,
    bg=BG,
    width=350,
    padx=24,
)
right_frame.pack(
    side="right",
    fill="both",
    expand=True,
)


# Left column: work area
tk.Label(
    left_frame,
    text="BUSINESS TYCOON",
    font=("Segoe UI", 20, "bold"),
    fg=GOLD,
    bg=BG,
).pack(pady=(34, 30))

money_label = tk.Label(
    left_frame,
    text="£100",
    font=("Segoe UI", 34, "bold"),
    fg=WHITE,
    bg=BG,
)
money_label.pack(pady=(12, 4))

click_label = tk.Label(
    left_frame,
    text="£10 per click",
    font=("Segoe UI", 11),
    fg=GREY,
    bg=BG,
)
click_label.pack()

work_button = tk.Button(
    left_frame,
    text="WORK",
    command=work,
    font=("Segoe UI", 17, "bold"),
    bg=GREEN,
    fg=WHITE,
    activebackground=GREEN_HOVER,
    activeforeground=WHITE,
    relief="flat",
    bd=0,
    cursor="hand2",
    width=15,
    height=3,
)
work_button.pack(pady=36)
button_hover(
    work_button,
    lambda: GREEN,
    GREEN_HOVER,
)

bonus_button = tk.Button(
    left_frame,
    text="✦  BUSINESS BONUS!  ✦",
    command=activate_bonus,
    font=("Segoe UI", 10, "bold"),
    bg=GOLD,
    fg="#17202D",
    activebackground="#FFDA75",
    relief="flat",
    bd=0,
    cursor="hand2",
    padx=16,
    pady=10,
)


# Middle column: business dashboard
tk.Label(
    middle_frame,
    text="BUSINESS DASHBOARD",
    font=("Segoe UI", 16, "bold"),
    fg=GOLD,
    bg=PANEL,
).pack(pady=(30, 20))

level_label = tk.Label(
    middle_frame,
    text="LEVEL 1  ·  Startup",
    font=("Segoe UI", 12, "bold"),
    fg=WHITE,
    bg=PANEL,
)
level_label.pack(pady=12)

progress = ttk.Progressbar(
    middle_frame,
    length=280,
    maximum=100,
)
progress.pack(pady=7)

progress_text = tk.Label(
    middle_frame,
    text="",
    font=("Segoe UI", 9),
    fg=GREY,
    bg=PANEL,
)
progress_text.pack(pady=(3, 0))

income_label = tk.Label(
    middle_frame,
    text="",
    font=("Segoe UI", 13, "bold"),
    fg=WHITE,
    bg=PANEL,
)
income_label.pack(pady=24)

total_label = tk.Label(
    middle_frame,
    text="",
    font=("Segoe UI", 9),
    fg=GREY,
    bg=PANEL,
)
total_label.pack(pady=8)

clicks_label = tk.Label(
    middle_frame,
    text="",
    font=("Segoe UI", 9),
    fg=GREY,
    bg=PANEL,
)
clicks_label.pack(pady=8)

message_label = tk.Label(
    middle_frame,
    text="Build your business empire!",
    font=("Segoe UI", 10),
    fg=WHITE,
    bg=PANEL,
    wraplength=280,
)
message_label.pack(pady=24)

save_button = tk.Button(
    middle_frame,
    text="SAVE PROGRESS",
    command=save_game,
    bg=PANEL_ALT,
    fg=WHITE,
    activebackground="#34445B",
    activeforeground=WHITE,
    relief="flat",
    bd=0,
    cursor="hand2",
    font=("Segoe UI", 9, "bold"),
    padx=20,
    pady=10,
)
save_button.pack(pady=8)
button_hover(
    save_button,
    lambda: PANEL_ALT,
    "#34445B",
)

restart_button = tk.Button(
    middle_frame,
    text="RESTART GAME",
    command=restart_game,
    bg="#4A3038",
    fg=WHITE,
    activebackground="#633B47",
    activeforeground=WHITE,
    relief="flat",
    bd=0,
    cursor="hand2",
    font=("Segoe UI", 9, "bold"),
    padx=20,
    pady=10,
)
restart_button.pack(pady=6)
button_hover(
    restart_button,
    lambda: "#4A3038",
    "#633B47",
)


# Right column: upgrade shop
tk.Label(
    right_frame,
    text="UPGRADE SHOP",
    font=("Segoe UI", 17, "bold"),
    fg=GOLD,
    bg=BG,
).pack(pady=(30, 18))

buy_mode_frame = tk.Frame(
    right_frame,
    bg=BG,
)
buy_mode_frame.pack(
    fill="x",
    pady=(0, 10),
)

tk.Label(
    buy_mode_frame,
    text="BUY",
    font=("Segoe UI", 9, "bold"),
    fg=GREY,
    bg=BG,
).pack(
    side="left",
    padx=(0, 8),
)

buy_one_button = tk.Button(
    buy_mode_frame,
    text="1×",
    command=lambda: set_buy_quantity(1),
    font=("Segoe UI", 9, "bold"),
    bg=GREEN,
    fg=WHITE,
    activebackground=GREEN_HOVER,
    activeforeground=WHITE,
    relief="flat",
    bd=0,
    cursor="hand2",
    padx=12,
    pady=5,
)
buy_one_button.pack(
    side="left",
    padx=3,
)

buy_ten_button = tk.Button(
    buy_mode_frame,
    text="10×",
    command=lambda: set_buy_quantity(10),
    font=("Segoe UI", 9, "bold"),
    bg="#303B4C",
    fg=WHITE,
    activebackground="#3B485A",
    activeforeground=WHITE,
    relief="flat",
    bd=0,
    cursor="hand2",
    padx=12,
    pady=5,
)
buy_ten_button.pack(
    side="left",
    padx=3,
)

buy_hundred_button = tk.Button(
    buy_mode_frame,
    text="100×",
    command=lambda: set_buy_quantity(100),
    font=("Segoe UI", 9, "bold"),
    bg="#303B4C",
    fg=WHITE,
    activebackground="#3B485A",
    activeforeground=WHITE,
    relief="flat",
    bd=0,
    cursor="hand2",
    padx=12,
    pady=5,
)
buy_hundred_button.pack(
    side="left",
    padx=3,
)

shop_buttons = {}

shop_scroll_frame = tk.Frame(
    right_frame,
    bg=BG,
)
shop_scroll_frame.pack(
    fill="both",
    expand=True,
)

shop_canvas = tk.Canvas(
    shop_scroll_frame,
    bg=BG,
    highlightthickness=0,
    bd=0,
)
shop_scrollbar = ttk.Scrollbar(
    shop_scroll_frame,
    orient="vertical",
    command=shop_canvas.yview,
)
shop_canvas.configure(
    yscrollcommand=shop_scrollbar.set,
)
shop_scrollbar.pack(
    side="right",
    fill="y",
)
shop_canvas.pack(
    side="left",
    fill="both",
    expand=True,
)

shop_items_frame = tk.Frame(
    shop_canvas,
    bg=BG,
)
shop_window = shop_canvas.create_window(
    (0, 0),
    window=shop_items_frame,
    anchor="nw",
)


def update_shop_scroll_region(_event=None):
    shop_canvas.configure(
        scrollregion=shop_canvas.bbox("all")
    )


def resize_shop_items(event):
    shop_canvas.itemconfigure(
        shop_window,
        width=event.width,
    )


def scroll_shop(event):
    if event.delta:
        shop_canvas.yview_scroll(
            int(-event.delta / 120),
            "units",
        )


shop_items_frame.bind(
    "<Configure>",
    update_shop_scroll_region,
)
shop_canvas.bind(
    "<Configure>",
    resize_shop_items,
)
shop_canvas.bind_all(
    "<MouseWheel>",
    scroll_shop,
)

click_section_label = tk.Label(
    shop_items_frame,
    text="CLICK POWER  ·  boosts each work click",
    font=("Segoe UI", 9, "bold"),
    fg="#8DD8F5",
    bg=BG,
    anchor="w",
)
click_section_label.pack(
    fill="x",
    pady=(4, 8),
)

for item_id, item in upgrades.items():
    if item["type"] != "click":
        continue

    button = tk.Button(
        shop_items_frame,
        command=lambda key=item_id: buy_upgrade(key),
        font=("Segoe UI", 9, "bold"),
        bg="#284D61",
        fg=WHITE,
        activebackground="#32627B",
        activeforeground=WHITE,
        relief="flat",
        bd=0,
        cursor="hand2",
        width=30,
        height=3,
        justify="left",
        anchor="w",
        padx=13,
    )
    button.pack(
        pady=4,
        fill="x",
    )
    button.bind(
        "<Enter>",
        lambda _event, current_button=button: current_button.configure(
            bg="#32627B"
        ),
    )
    button.bind(
        "<Leave>",
        lambda _event, current_button=button, key=item_id: current_button.configure(
            bg=(
                "#284D61"
                if money >= upgrades[key]["cost"]
                else "#303B4C"
            )
        ),
    )
    shop_buttons[item_id] = button

income_section_label = tk.Label(
    shop_items_frame,
    text="PASSIVE INCOME  ·  earns money every second",
    font=("Segoe UI", 9, "bold"),
    fg="#C8A7FF",
    bg=BG,
    anchor="w",
)
income_section_label.pack(
    fill="x",
    pady=(16, 8),
)

for item_id, item in upgrades.items():
    if item["type"] != "auto":
        continue

    button = tk.Button(
        shop_items_frame,
        command=lambda key=item_id: buy_upgrade(key),
        font=("Segoe UI", 9, "bold"),
        bg="#493B67",
        fg=WHITE,
        activebackground="#5B4A80",
        activeforeground=WHITE,
        relief="flat",
        bd=0,
        cursor="hand2",
        width=30,
        height=3,
        justify="left",
        anchor="w",
        padx=13,
    )
    button.pack(
        pady=4,
        fill="x",
    )
    button.bind(
        "<Enter>",
        lambda _event, current_button=button: current_button.configure(
            bg="#5B4A80"
        ),
    )
    button.bind(
        "<Leave>",
        lambda _event, current_button=button, key=item_id: current_button.configure(
            bg=(
                "#493B67"
                if money >= upgrades[key]["cost"]
                else "#303B4C"
            )
        ),
    )
    shop_buttons[item_id] = button


# Start the game
load_game()
calculate_level()
update_dashboard()

window.after(
    1000,
    automatic_income,
)
window.after(
    20000,
    random_bonus,
)

window.mainloop()
