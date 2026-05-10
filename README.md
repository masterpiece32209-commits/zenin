import asyncio
from aiogram import Bot, Dispatcher, F, types
from aiogram.filters import CommandStart
from aiogram.types import InlineKeyboardMarkup, InlineKeyboardButton

TOKEN = "8730997666:AAGql6UAd-T7xP2nOJvFLwiv4QXKk-_i9qs"

bot = Bot(token=TOKEN)
dp = Dispatcher()

# ------------------------
# STATE
# ------------------------

user_current_product = {}

PRODUCT_PHOTOS = {
    "windows": "AgACAgIAAxkBAAMoagABmonq6dbcU9ISMi6jCQABKjX7PwAC2RZrG_K2AUi0Nu1Lwb9JhAEAAwIAA3kAAzsE",
    "android": "AgACAgIAAxkBAAONagABphETDXuzshiH2U5afmE5hCEaAAIgF2sb8rYBSLAniN7YXScxAQADAgADeQADOwQ",
    "ios": "AgACAgIAAxkBAAOPagABpiezirl1kp0y-TjFRNqA7LpwAAIhF2sb8rYBSOvVEf3RVUnaAQADAgADeQADOwQ"
}

# ------------------------
# 🔥 ТВОИ ОПИСАНИЯ (НЕ ТРОГАЮ)
# ------------------------

PRODUCT_CAPTIONS = {
    "windows": """Версия для ПК без root-прав. Простая установка, максимальный функционал и быстрые обновления под новые версии игры.

Поддержка последней версии игры (0.38.2)

Данный продукт работает с эмуляторами: Bluestacks 5, MSI, LD Player, Nox и другие 64-bit эмуляторы — без root-прав

Поддерживаются способы входа: VK, Facebook, Google Play

Функционал версии:
https://t.me/ZeninFAQ/3""",

    "android": """Версия для телефонов и планшетов на Android без root-прав. Простая установка, максимальный функционал и быстрые обновления под новые версии игры.

Поддержка последней версии игры (0.38.2)

Данный продукт работает с Android устройствами версии 8-16

Поддерживаются способы входа: VK, Facebook, Google Play

Функционал версии:
https://t.me/ZeninFAQ/7""",

    "ios": """Версия для iPhone/iPad на iOS без Jailbreak. Простая установка, множество функций и быстрые обновления под новые версии игры.

Поддержка последней версии игры (0.38.2)

Данный продукт поддерживает все версии iOS, даже iOS 26

Не требует Jailbreak/TrollStore

Функционал iPA версии:
https://t.me/ZeninFAQ/6"""
}

# ------------------------
# KEYBOARDS
# ------------------------

def kb_start():
    return InlineKeyboardMarkup(inline_keyboard=[
        [InlineKeyboardButton(text="Приобрести ключ 🔑", callback_data="catalog")],
        [InlineKeyboardButton(text="Наши отзывы 💬", url="https://t.me/+-2Rm0kHYUi9hZmMy")]
    ])

def kb_catalog():
    return InlineKeyboardMarkup(inline_keyboard=[
        [InlineKeyboardButton(text="Zenin PC  🖥️", callback_data="windows")],
        [InlineKeyboardButton(text="Zenin APK Android 📱", callback_data="android")],
        [InlineKeyboardButton(text="Zenin iPA iPhone/iPad 📱", callback_data="ios")],
        [InlineKeyboardButton(text="Назад ⬅️", callback_data="start")]
    ])

def kb_buy():
    return InlineKeyboardMarkup(inline_keyboard=[
        [InlineKeyboardButton(text="Приобрести навсегда за 400 RUB", callback_data="buy")],
        [InlineKeyboardButton(text="Назад ⬅️", callback_data="catalog")]
    ])

def kb_payment():
    return InlineKeyboardMarkup(inline_keyboard=[
        [InlineKeyboardButton(text="Оплатить RU картой 💳", callback_data="card")],
        [InlineKeyboardButton(text="Оплатить по ссылке 🔗", url="https://goo.su/j00oZx")],
        [InlineKeyboardButton(text="Назад ⬅️", callback_data="back_product")]
    ])

def kb_card():
    return InlineKeyboardMarkup(inline_keyboard=[
        [InlineKeyboardButton(text="Проверить оплату ✅", callback_data="paid")],
        [InlineKeyboardButton(text="Назад ⬅️", callback_data="payment")]
    ])

def kb_paid_check():
    return InlineKeyboardMarkup(inline_keyboard=[
        [InlineKeyboardButton(text="Проверить повторно 🔄", callback_data="check_paid")],
        [InlineKeyboardButton(text="Назад ⬅️", callback_data="payment")]
    ])

# ------------------------
# START
# ------------------------

@dp.message(CommandStart())
async def start(message: types.Message):
    await message.answer(
        "Доброго времени суток. Тебя приветствует Zenin!\nДанный бот поможет тебе приобрести многофункциональный софт для Standoff 2, с которым ты сможешь побеждать каждую катку!",
        reply_markup=kb_start()
    )

# ------------------------
# CATALOG
# ------------------------

@dp.callback_query(F.data == "catalog")
async def catalog(callback: types.CallbackQuery):
    await callback.message.delete()

    await bot.send_message(
        callback.message.chat.id,
        "Выбери тип устройства для внедрения софта:",
        reply_markup=kb_catalog()
    )

    await callback.answer()

# ------------------------
# PRODUCT
# ------------------------

async def open_product(callback, key):
    user_current_product[callback.from_user.id] = key

    await callback.message.delete()

    await bot.send_photo(
        chat_id=callback.message.chat.id,
        photo=PRODUCT_PHOTOS[key],
        caption=PRODUCT_CAPTIONS[key],
        reply_markup=kb_buy()
    )

    await callback.answer()

@dp.callback_query(F.data == "windows")
async def windows(callback: types.CallbackQuery):
    await open_product(callback, "windows")

@dp.callback_query(F.data == "android")
async def android(callback: types.CallbackQuery):
    await open_product(callback, "android")

@dp.callback_query(F.data == "ios")
async def ios(callback: types.CallbackQuery):
    await open_product(callback, "ios")

# ------------------------
# BUY
# ------------------------

@dp.callback_query(F.data == "buy")
async def buy(callback: types.CallbackQuery):
    await callback.message.delete()

    await bot.send_message(
        callback.message.chat.id,
        "💳 Выберите способ оплаты:",
        reply_markup=kb_payment()
    )

    await callback.answer()

# ------------------------
# BACK PRODUCT
# ------------------------

@dp.callback_query(F.data == "back_product")
async def back_product(callback: types.CallbackQuery):
    product = user_current_product.get(callback.from_user.id, "windows")

    await callback.message.delete()

    await bot.send_photo(
        chat_id=callback.message.chat.id,
        photo=PRODUCT_PHOTOS[product],
        caption=PRODUCT_CAPTIONS[product],
        reply_markup=kb_buy()
    )

    await callback.answer()

# ------------------------
# PAYMENT
# ------------------------

@dp.callback_query(F.data == "payment")
async def payment(callback: types.CallbackQuery):
    await callback.message.delete()

    await bot.send_message(
        callback.message.chat.id,
        "Выберите способ оплаты:",
        reply_markup=kb_payment()
    )

    await callback.answer()

# ------------------------
# CARD
# ------------------------

@dp.callback_query(F.data == "card")
async def card(callback: types.CallbackQuery):
    await callback.message.delete()

    await bot.send_message(
        callback.message.chat.id,
        """Оплата RU картой 💳

⏰ Время на оплату: 30 минут
💰 Итоговая сумма: <code>400</code> ₽ 

Номер карты для перевода: 
<code>2204 1201 1278 8001</code> 👈 нажмите для копирования 

Откройте любое банковское приложение и осуществите перевод точной суммы по указанной карте.""",
        reply_markup=kb_card(),
        parse_mode="HTML"
    )

    await callback.answer()

# ------------------------
# PAID
# ------------------------

@dp.callback_query(F.data == "paid")
async def paid(callback: types.CallbackQuery):
    await callback.message.edit_text("⏳ Проверяем оплату...")

    await asyncio.sleep(2)

    await callback.message.edit_text(
        "❌ Оплата не найдена",
        reply_markup=kb_paid_check()
    )

    await callback.answer()

@dp.callback_query(F.data == "check_paid")
async def check_paid(callback: types.CallbackQuery):
    await callback.message.edit_text("⏳ Повторная проверка оплаты...")

    await asyncio.sleep(2)

    await callback.message.edit_text(
        "❌ Оплата не найдена",
        reply_markup=kb_paid_check()
    )

    await callback.answer()

# ------------------------
# START BACK
# ------------------------

@dp.callback_query(F.data == "start")
async def back_start(callback: types.CallbackQuery):
    await callback.message.delete()

    await bot.send_message(
        callback.message.chat.id,
        "Доброго времени суток. Тебя приветствует Zenin!\nДанный бот поможет тебе приобрести многофункциональный софт для Standoff 2, с которым ты сможешь побеждать каждую катку!",
        reply_markup=kb_start()
    )

    await callback.answer()

# ------------------------
# RUN
# ------------------------

async def main():
    await bot.delete_webhook(drop_pending_updates=True)
    print("Bot started")
    await dp.start_polling(bot)

if __name__ == "__main__":
    asyncio.run(main())
