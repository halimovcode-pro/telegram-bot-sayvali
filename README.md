[python.py](https://github.com/user-attachments/files/25195835/python.py)
import logging
import asyncio
from aiogram import Bot, Dispatcher, types, F
from aiogram.filters import Command
from aiogram.fsm.context import FSMContext
from aiogram.fsm.state import State, StatesGroup
from aiogram.fsm.storage.memory import MemoryStorage
from aiogram.client.default import DefaultBotProperties
from aiogram.types import (ReplyKeyboardMarkup, KeyboardButton, 
                           InlineKeyboardMarkup, InlineKeyboardButton)

# --- ТАНЗИМОТ ---
API_TOKEN = '8383108204:AAGjhU8rUMtODo0eatvujkTodtKAxhrdNuo'
ADMIN_ID = 7544655361 
COURIER_ID = 7544655361 
DELIVERY_PRICE = 10 

logging.basicConfig(level=logging.INFO)
bot = Bot(token=API_TOKEN, default=DefaultBotProperties(parse_mode="Markdown"))
dp = Dispatcher(storage=MemoryStorage())

# Базаи муваққатӣ
daily_sales = {"total": 0, "orders_count": 0}
user_orders = {}
users_db = {} 
active_deliveries = {}

# --- МЕНЮҲО ---
MENU_SAHAR = {
    "🍳 Тухм бирён 10 сомони": {"p": 10, "img": "https://raw.githubusercontent.com/AIGemini-Images/Food/main/eggs.jpg"}, 
    "🥣 Ширчой 15 сомони": {"p": 15, "img": "https://raw.githubusercontent.com/AIGemini-Images/Food/main/shirchoy.png"}, 
    "🍯 Қаймоқ 15 сомони": {"p": 15, "img": "https://raw.githubusercontent.com/AIGemini-Images/Food/main/kaymok.png"}, 
    "🍞 Нони гарм 4 сомони": {"p": 4, "img": "https://raw.githubusercontent.com/AIGemini-Images/Food/main/non.jpg"}, 
    "☕ Чой": {"p": 3, "img": "https://raw.githubusercontent.com/AIGemini-Images/Food/main/tea.jpg"} 
}

SHASHLIK_MEAT = {
    "🍢 Фарш 20 сомони": {"p": 20, "img": "https://raw.githubusercontent.com/AIGemini-Images/Food/main/plov.jpg"},
    "🥩 Кускавой 25 сомони": {"p": 25, "img": "https://raw.githubusercontent.com/AIGemini-Images/Food/main/plov.jpg"},
    "🍖 Гусфандӣ 35 сомони": {"p": 35, "img": "https://raw.githubusercontent.com/AIGemini-Images/Food/main/plov.jpg"},
    "🥓 Нежный 25 сомони": {"p": 25, "img": "https://raw.githubusercontent.com/AIGemini-Images/Food/main/plov.jpg"},
    "🔥 Аҷоиб 30 сомони": {"p": 30, "img": "https://raw.githubusercontent.com/AIGemini-Images/Food/main/plov.jpg"}
}
SHASHLIK_CHICKEN = {
    "🍗 Табака 60 сомони": {"p": 60, "img": "https://raw.githubusercontent.com/AIGemini-Images/Food/main/plov.jpg"},
    "🍗 Мурғӣ 20 сомони": {"p": 20, "img": "https://raw.githubusercontent.com/AIGemini-Images/Food/main/plov.jpg"},
    "🍗 Крылышки 25 сомони": {"p": 25, "img": "https://raw.githubusercontent.com/AIGemini-Images/Food/main/plov.jpg"}
}
FOOD_MILLI = {
    "🍚 Оши палов 35 сомони": {"p": 35, "img": "https://raw.githubusercontent.com/AIGemini-Images/Food/main/plov.jpg"},
    "🥘 Шӯрбо 25 сомони": {"p": 25, "img": "https://raw.githubusercontent.com/AIGemini-Images/Food/main/plov.jpg"},
    "🥟 Манту 30 сомони": {"p": 30, "img": "https://raw.githubusercontent.com/AIGemini-Images/Food/main/plov.jpg"}
}
DRINKS = {
    "🥤 Кола 1л 12 сомони": {"p": 12, "img": "https://raw.githubusercontent.com/AIGemini-Images/Food/main/drinks.jpg"},
    "🥤 Фанта 1л 12 сомони": {"p": 12, "img": "https://raw.githubusercontent.com/AIGemini-Images/Food/main/drinks.jpg"},
    "💧 Об (без газа) 5 сомони": {"p": 5, "img": "https://raw.githubusercontent.com/AIGemini-Images/Food/main/drinks.jpg"},
    "🥤 Лимонад 10 сомони": {"p": 10, "img": "https://raw.githubusercontent.com/AIGemini-Images/Food/main/drinks.jpg"},
    "🧃 Шарбат (Сок) 15 сомони": {"p": 15, "img": "https://raw.githubusercontent.com/AIGemini-Images/Food/main/drinks.jpg"}
}

ALL_ITEMS = {**MENU_SAHAR, **SHASHLIK_MEAT, **SHASHLIK_CHICKEN, **FOOD_MILLI, **DRINKS}

class OrderState(StatesGroup):
    waiting_for_quantity = State()
    waiting_for_address = State()
    waiting_for_phone = State()
    waiting_for_payment = State()
    waiting_for_bank_choice = State()
    waiting_for_receipt = State()

# --- КЛАВИАТУРАҲО ---
def main_menu_kb(user_id):
    bonus = users_db.get(user_id, {}).get("bonus", 0)
    kb = [
        [KeyboardButton(text="🌅 Менюи Саҳарӣ"), KeyboardButton(text="☀️ Менюи Обед/Шом")],
        [KeyboardButton(text="🛒 Сабад"), KeyboardButton(text=f"🎁 Бонус: {bonus}с")],
        [KeyboardButton(text="❌ Тоза кардан")]
    ]
    return ReplyKeyboardMarkup(keyboard=kb, resize_keyboard=True)

def admin_status_kb(uid):
    return InlineKeyboardMarkup(inline_keyboard=[
        [InlineKeyboardButton(text="👨‍🍳 Омодасозӣ", callback_data=f"st_cooking_{uid}")],
        [InlineKeyboardButton(text="🚴‍♂️ Ба Курер супоридан", callback_data=f"st_courier_{uid}")]
    ])

def courier_kb(user_phone, uid):
    return InlineKeyboardMarkup(inline_keyboard=[
        [InlineKeyboardButton(text="📞 Занг ба мизоҷ", url=f"tel:{user_phone}")],
        [InlineKeyboardButton(text="✅ Расонида шуд", callback_data=f"st_done_{uid}")]
    ])

# --- ОСНОВНЫЕ КОМАНДЫ ---
@dp.message(Command("start"))
async def cmd_start(message: types.Message, state: FSMContext):
    await state.clear()
    uid = message.from_user.id
    if uid not in users_db: users_db[uid] = {"bonus": 0}
    await message.answer("Хуш омадед ба Шашлики (Ҳоҷи Сайвали)!", reply_markup=main_menu_kb(uid))

# --- ЛОГИКА МЕНЮ (Тартиби ислоҳшуда) ---
@dp.message(F.text == "🌅 Менюи Саҳарӣ")
async def show_sahar(message: types.Message):
    kb = [[KeyboardButton(text=item)] for item in MENU_SAHAR.keys()]
    kb.append([KeyboardButton(text="🔙 Ба қафо")])
    await message.answer("🌅 Хӯрокҳои саҳарӣ:", reply_markup=ReplyKeyboardMarkup(keyboard=kb, resize_keyboard=True))

@dp.message(F.text == "☀️ Менюи Обед/Шом")
async def show_cats(message: types.Message):
    kb = [
        [KeyboardButton(text="🍜 Хӯрокҳои милли"), KeyboardButton(text="🍢 Шашликҳо")],
        [KeyboardButton(text="🥤 Нӯшокиҳо")],
        [KeyboardButton(text="🔙 Ба қафо")]
    ]
    await message.answer("Категорияро интихоб кунед:", reply_markup=ReplyKeyboardMarkup(keyboard=kb, resize_keyboard=True))

@dp.message(F.text == "🥤 Нӯшокиҳо")
async def show_drinks(message: types.Message):
    kb = [[KeyboardButton(text=item)] for item in DRINKS.keys()]
    kb.append([KeyboardButton(text="🔙 Ба қафо")])
    await message.answer("🥤 Нӯшокиҳо:", reply_markup=ReplyKeyboardMarkup(keyboard=kb, resize_keyboard=True))

@dp.message(F.text == "🍜 Хӯрокҳои милли")
async def show_milli(message: types.Message):
    kb = [[KeyboardButton(text=item)] for item in FOOD_MILLI.keys()]
    kb.append([KeyboardButton(text="🔙 Ба қафо")])
    await message.answer("🍜 Хӯрокҳои милли:", reply_markup=ReplyKeyboardMarkup(keyboard=kb, resize_keyboard=True))

@dp.message(F.text == "🍢 Шашликҳо")
async def show_shashliks(message: types.Message):
    items = {**SHASHLIK_MEAT, **SHASHLIK_CHICKEN}
    kb = [[KeyboardButton(text=item)] for item in items.keys()]
    kb.append([KeyboardButton(text="🔙 Ба қафо")])
    await message.answer("🍢 Шашликҳо:", reply_markup=ReplyKeyboardMarkup(keyboard=kb, resize_keyboard=True))

# --- ТАНҲО БАЪДИ КАТЕГОРИЯҲО ТАФТИШИ ТОВАРҲО ---
@dp.message(F.text.in_(ALL_ITEMS.keys()))
async def ask_qty(message: types.Message, state: FSMContext):
    food_name = message.text
    food_data = ALL_ITEMS[food_name]
    await state.update_data(chosen_food=food_name)
    await state.set_state(OrderState.waiting_for_quantity)
    kb = [[KeyboardButton(text=str(i)) for i in range(1, 6)], [KeyboardButton(text="🔙 Ба қафо")]]
    try:
        await message.answer_photo(photo=food_data["img"], caption=f"🍱 **{food_name}**\n\nЧанд адад?", reply_markup=ReplyKeyboardMarkup(keyboard=kb, resize_keyboard=True))
    except:
        await message.answer(f"🍱 **{food_name}**\n\nЧанд адад?", reply_markup=ReplyKeyboardMarkup(keyboard=kb, resize_keyboard=True))

@dp.message(OrderState.waiting_for_quantity)
async def add_to_cart(message: types.Message, state: FSMContext):
    if message.text == "🔙 Ба қафо": return await cmd_start(message, state)
    if not message.text.isdigit(): return await message.answer("Ададро бо рақам ворид кунед!")
    data = await state.get_data()
    uid = message.from_user.id
    if uid not in user_orders: user_orders[uid] = []
    for _ in range(int(message.text)): user_orders[uid].append(data['chosen_food'])
    await message.answer("✅ Илова шуд!", reply_markup=main_menu_kb(uid))
    await state.clear()

# --- САБАД ВА ОФОРМЛЕНИЕ ---
@dp.message(F.text == "🛒 Сабад")
async def show_cart(message: types.Message):
    uid = message.from_user.id
    items = user_orders.get(uid, [])
    if not items: return await message.answer("Сабад холӣ аст.")
    total = sum(ALL_ITEMS[i]["p"] for i in items)
    summary = "\n".join([f"▫️ {item} x {items.count(item)}" for item in set(items)])
    btn = InlineKeyboardMarkup(inline_keyboard=[[InlineKeyboardButton(text="✅ Тасдиқи фармоиш", callback_data="order")]])
    await message.answer(f"📝 **Сабади шумо:**\n{summary}\n\nДоставка: {DELIVERY_PRICE}с\nҲамагӣ: {total + DELIVERY_PRICE}с", reply_markup=btn)

@dp.callback_query(F.data == "order")
async def start_order(callback: types.CallbackQuery, state: FSMContext):
    await state.set_state(OrderState.waiting_for_address)
    kb = [[KeyboardButton(text="📍 Локатсия", request_location=True)], [KeyboardButton(text="🔙 Ба қафо")]]
    await callback.message.answer("📍 Суроға ё локатсияро фиристед:", reply_markup=ReplyKeyboardMarkup(keyboard=kb, resize_keyboard=True))

@dp.message(OrderState.waiting_for_address)
async def get_addr(message: types.Message, state: FSMContext):
    addr = f"📍 Google Maps: {message.location.latitude},{message.location.longitude}" if message.location else message.text
    await state.update_data(addr=addr)
    await state.set_state(OrderState.waiting_for_phone)
    kb = [[KeyboardButton(text="📞 Фиристодани рақам", request_contact=True)], [KeyboardButton(text="🔙 Ба қафо")]]
    await message.answer("📱 Рақами телефони худро тасдиқ кунед:", reply_markup=ReplyKeyboardMarkup(keyboard=kb, resize_keyboard=True))

@dp.message(OrderState.waiting_for_phone)
async def get_phone(message: types.Message, state: FSMContext):
    phone = message.contact.phone_number if message.contact else message.text
    await state.update_data(phone=phone)
    await state.set_state(OrderState.waiting_for_payment)
    kb = [[KeyboardButton(text="💵 Нақдӣ"), KeyboardButton(text="💳 Корт")]]
    await message.answer("💰 Намуди пардохт:", reply_markup=ReplyKeyboardMarkup(keyboard=kb, resize_keyboard=True))

@dp.message(OrderState.waiting_for_payment)
async def process_pay(message: types.Message, state: FSMContext):
    if message.text == "💳 Корт":
        await state.set_state(OrderState.waiting_for_bank_choice)
        kb = [[KeyboardButton(text="🏦 Душанбе Сити")], [KeyboardButton(text="🏦 Алиф Банк"), KeyboardButton(text="🏦 Банк Эсхата")]]
        await message.answer("Бонкро интихоб кунед:", reply_markup=ReplyKeyboardMarkup(keyboard=kb, resize_keyboard=True))
    else:
        await finish_order(message, state, "Нақдӣ")

@dp.message(OrderState.waiting_for_bank_choice)
async def select_bank(message: types.Message, state: FSMContext):
    my_number = "988324049" 
    await state.update_data(chosen_bank=message.text)
    await state.set_state(OrderState.waiting_for_receipt)
    await message.answer(f"Пардохт ба {message.text}: `{my_number}`\n\nСкриншоти чекро фиристед.", reply_markup=ReplyKeyboardMarkup(keyboard=[[KeyboardButton(text="🔙 Ба қафо")]], resize_keyboard=True))

@dp.message(OrderState.waiting_for_receipt)
async def get_receipt(message: types.Message, state: FSMContext):
    if not message.photo: return await message.answer("Лутфан сурати чекро фиристед!")
    data = await state.get_data()
    uid = message.from_user.id
    items = user_orders.get(uid, [])
    total = sum(ALL_ITEMS[i]["p"] for i in items) + DELIVERY_PRICE
    admin_msg = (f"📑 **ТАФТИШИ ЧЕК**\n👤 @{message.from_user.username}\n💰 Сумма: {total}с\n🏦 {data.get('chosen_bank')}\n📞 {data.get('phone')}\n📍 {data.get('addr')}")
    kb = InlineKeyboardMarkup(inline_keyboard=[[InlineKeyboardButton(text="✅ Тасдиқ", callback_data=f"check_ok_{uid}_{total}")], [InlineKeyboardButton(text="❌ Рад", callback_data=f"check_no_{uid}")]])
    await bot.send_photo(ADMIN_ID, message.photo[-1].file_id, caption=admin_msg, reply_markup=kb)
    await message.answer("⏳ **Чеки шумо ба админ рафт. Интизор шавед.**")
    await state.clear()

# --- СИСТЕМАИ СТАТУС ВА КУРЕР ---
@dp.callback_query(F.data.startswith('check_'))
async def admin_check_process(c: types.CallbackQuery):
    parts = c.data.split("_")
    action, uid = parts[1], int(parts[2])
    if action == "ok":
        total_sum = int(parts[3])
        daily_sales["total"] += total_sum
        daily_sales["orders_count"] += 1
        bonus = int(total_sum * 0.05)
        if uid not in users_db: users_db[uid] = {"bonus": 0}
        users_db[uid]["bonus"] += bonus
        await bot.send_message(uid, f"✅ Чеки шумо тасдиқ шуд! Бонус: +{bonus}с", reply_markup=admin_status_kb(uid))
        await c.message.edit_caption(caption=c.message.caption + f"\n\n✅ ТАСДИҚ ШУД (+{bonus}с)", reply_markup=admin_status_kb(uid))
        user_orders[uid] = []
    else:
        await bot.send_message(uid, "❌ Чеки шумо рад шуд.")
    await c.answer()

@dp.callback_query(F.data.startswith('st_'))
async def status_manager(c: types.CallbackQuery):
    _, status, uid = c.data.split("_")
    uid = int(uid)
    if status == "cooking":
        await bot.send_message(uid, "👨‍🍳 Фармоиши шумо дар ҳоли омодасозӣ аст!")
        await c.answer("Статус: Омодасозӣ")
    elif status == "courier":
        active_deliveries[COURIER_ID] = uid
        await bot.send_message(COURIER_ID, f"📦 Закаси нав!\nID: {uid}\nЛутфан 'Live Location'-ро фаъол кунед.", reply_markup=courier_kb("Рақам", uid))
        await bot.send_message(uid, "🚴‍♂️ Фармоиш ба курер супорида шуд! Дар харита пайгирӣ кунед.")
        await c.answer("Ба курер супорида шуд")
    elif status == "done":
        await bot.send_message(uid, "✅ Иштиҳои ҷон! Фармоиш расид.")
        if COURIER_ID in active_deliveries: del active_deliveries[COURIER_ID]
        await c.message.delete()
        await c.answer("Фармоиш тамом шуд")

@dp.message(F.location)
async def handle_live_location(message: types.Message):
    cid = message.from_user.id
    if cid == COURIER_ID and cid in active_deliveries:
        await bot.send_location(chat_id=active_deliveries[cid], latitude=message.location.latitude, longitude=message.location.longitude, live_period=900)

async def finish_order(message: types.Message, state: FSMContext, p_type: str):
    data = await state.get_data()
    uid = message.from_user.id
    items = user_orders.get(uid, [])
    total = sum(ALL_ITEMS[i]["p"] for i in items) + DELIVERY_PRICE
    daily_sales["total"] += total
    daily_sales["orders_count"] += 1
    bonus = int(total * 0.05)
    if uid not in users_db: users_db[uid] = {"bonus": 0}
    users_db[uid]["bonus"] += bonus
    rep = f"🔔 **ЗАКАЗИ НАҚДӢ**\n👤 @{message.from_user.username}\n📞 {data.get('phone')}\n📍 {data.get('addr')}\n💰 Сумма: {total}с"
    await bot.send_message(ADMIN_ID, rep, reply_markup=admin_status_kb(uid))
    await message.answer(f"🚀 Қабул шуд! Бонус: +{bonus}с", reply_markup=main_menu_kb(uid))
    user_orders[uid] = []
    await state.clear()

@dp.message(F.text == "❌ Тоза кардан")
async def clear_cart(m: types.Message):
    user_orders[m.from_user.id] = []
    await m.answer("Сабад тоза шуд.", reply_markup=main_menu_kb(m.from_user.id))

@dp.message(F.text == "🔙 Ба қафо")
async def back(m: types.Message, state: FSMContext):
    await state.clear()
    await cmd_start(m, state)

async def main():
    await dp.start_polling(bot)

if __name__ == '__main__':
    asyncio.run(main())
