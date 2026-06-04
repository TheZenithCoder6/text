from pyrogram import Client, filters
from pyrogram.types import (
    Message, InlineKeyboardMarkup, InlineKeyboardButton, CallbackQuery
)
from pyrogram.errors import FloodWait, UserIsBlocked, InputUserDeactivated
from db.database import get_all_user_ids, total_users
from helpers.admin_panel import is_admin
import asyncio

# Broadcast sessions (admin_id → data)
_sessions: dict[int, dict] = {}

# ─── Stop flag ────────────────────────────────────────────────
# Jab /stopbroadcast aaye toh True ho jaata hai
# Broadcast loop har iteration pe check karta hai
_stop_flag: dict[str, bool] = {"active": False}


def parse_buttons(text: str) -> tuple[str, InlineKeyboardMarkup | None]:
    lines = text.split("\n")
    clean_lines = []
    buttons = []
    for line in lines:
        line = line.strip()
        if line.startswith("[") and "|" in line and line.endswith("]"):
            inner = line[1:-1]
            parts = inner.split("|", 1)
            if len(parts) == 2:
                label = parts[0].strip()
                url   = parts[1].strip()
                buttons.append([InlineKeyboardButton(label, url=url)])
                continue
        clean_lines.append(line)
    clean_text = "\n".join(clean_lines).strip()
    markup = InlineKeyboardMarkup(buttons) if buttons else None
    return clean_text, markup


def register_broadcast(app: Client):

    # ── /broadcast ───────────────────────────────────────────────
    @app.on_message(filters.command("broadcast") & filters.private)
    async def broadcast_cmd(client: Client, message: Message):
        if not await is_admin(message.from_user.id):
            await message.reply("❌ Sirf admins broadcast kar sakte hain.")
            return

        # Agar pehle se chal raha hai toh rokо
        if _stop_flag["active"]:
            await message.reply("⚠️ Pehle se ek broadcast chal raha hai!\n/stopbroadcast se rokо phir dobara karo.")
            return

        total = await total_users()
        await message.reply(
            f"📢 **Broadcast Mode**\n\n"
            f"👥 Total users: **{total}**\n\n"
            f"Image attach karo caption ke saath.\n"
            f"Buttons ke liye:\n`[Button Text | https://link.com]`\n\n"
            f"Ya /cancel karo."
        )
        _sessions[message.from_user.id] = {"waiting": True}

    # ── /cancel ──────────────────────────────────────────────────
    @app.on_message(filters.command("cancel") & filters.private)
    async def cancel_cmd(client: Client, message: Message):
        if message.from_user.id in _sessions:
            _sessions.pop(message.from_user.id)
            await message.reply("❌ Broadcast cancel ho gaya.")

    # ── /stopbroadcast ───────────────────────────────────────────
    @app.on_message(filters.command("stopbroadcast") & filters.private)
    async def stop_broadcast_cmd(client: Client, message: Message):
        if not await is_admin(message.from_user.id):
            await message.reply("❌ Sirf admins use kar sakte hain.")
            return

        if not _stop_flag["active"]:
            await message.reply("ℹ️ Koi broadcast chal nahi raha abhi.")
            return

        _stop_flag["active"] = False  # ← flag off karo, loop rukega
        await message.reply(
            "🛑 **Broadcast rok diya!**\n\n"
            "Abhi tak jo gaye wo gaye — aage nahi jayenge."
        )

    # ── Image receive karo ───────────────────────────────────────
    @app.on_message(filters.private & filters.photo)
    async def receive_broadcast(client: Client, message: Message):
        user_id = message.from_user.id
        if user_id not in _sessions or not _sessions[user_id].get("waiting"):
            return

        caption_raw = message.caption or ""
        caption, markup = parse_buttons(caption_raw)

        _sessions[user_id] = {
            "waiting":  False,
            "photo_id": message.photo.file_id,
            "caption":  caption,
            "markup":   markup,
        }

        preview_markup = InlineKeyboardMarkup([
            *(markup.inline_keyboard if markup else []),
            [
                InlineKeyboardButton("✅ Send Karo", callback_data=f"bc_confirm_{user_id}"),
                InlineKeyboardButton("❌ Cancel",    callback_data=f"bc_cancel_{user_id}"),
            ]
        ])

        await message.reply_photo(
            photo=message.photo.file_id,
            caption=f"👀 **Preview:**\n\n{caption}" if caption else "👀 **Preview** (no caption)",
            reply_markup=preview_markup
        )

    # ── Confirm / Cancel callback ─────────────────────────────────
    @app.on_callback_query(filters.regex(r"^bc_(confirm|cancel)_(\d+)$"))
    async def broadcast_confirm(client: Client, callback: CallbackQuery):
        action   = callback.data.split("_")[1]
        admin_id = int(callback.data.split("_")[2])

        if callback.from_user.id != admin_id:
            await callback.answer("❌ Tumhara nahi hai yeh!", show_alert=True)
            return

        if action == "cancel":
            _sessions.pop(admin_id, None)
            await callback.message.edit_caption("❌ Broadcast cancel ho gaya.")
            return

        session = _sessions.get(admin_id)
        if not session:
            await callback.answer("❌ Session expire ho gaya.", show_alert=True)
            return

        photo_id = session["photo_id"]
        caption  = session["caption"]
        markup   = session["markup"]
        _sessions.pop(admin_id, None)

        # Stop flag ON karo — broadcast shuru
        _stop_flag["active"] = True

        await callback.message.edit_caption("📤 Bhej raha hoon...")

        user_ids = await get_all_user_ids()
        total    = len(user_ids)
        success  = 0
        failed   = 0
        blocked  = 0
        stopped  = False

        status_msg = await callback.message.reply(
            f"⏳ Broadcast shuru...\n"
            f"📊 0 / {total}\n\n"
            f"Rokna ho toh /stopbroadcast bhejo."
        )

        for i, uid in enumerate(user_ids, 1):

            # ── Har iteration pe stop check ──────────────────────
            if not _stop_flag["active"]:
                stopped = True
                break
            # ─────────────────────────────────────────────────────

            try:
                await client.send_photo(
                    chat_id=uid,
                    photo=photo_id,
                    caption=caption or None,
                    reply_markup=markup,
                )
                success += 1
            except FloodWait as e:
                await asyncio.sleep(e.value + 1)
                try:
                    await client.send_photo(uid, photo=photo_id,
                                            caption=caption or None, reply_markup=markup)
                    success += 1
                except Exception:
                    failed += 1
            except (UserIsBlocked, InputUserDeactivated):
                blocked += 1
            except Exception:
                failed += 1

            # Har 50 users pe progress update
            if i % 50 == 0:
                try:
                    await status_msg.edit(
                        f"⏳ Broadcast chal raha hai...\n"
                        f"✅ {success}  ❌ {failed}  🚫 {blocked}\n"
                        f"📊 {i} / {total}\n\n"
                        f"Rokna ho toh /stopbroadcast bhejo."
                    )
                except Exception:
                    pass

            await asyncio.sleep(0.05)

        # Stop flag OFF — broadcast khatam
        _stop_flag["active"] = False

        # Final report
        if stopped:
            await status_msg.edit(
                f"🛑 **Broadcast Roka Gaya!**\n\n"
                f"📊 Total: {total}\n"
                f"✅ Delivered: {success}\n"
                f"🚫 Blocked/Deleted: {blocked}\n"
                f"❌ Failed: {failed}\n"
                f"⏭ Baaki reh gaye: {total - i}"
            )
        else:
            await status_msg.edit(
                f"✅ **Broadcast Complete!**\n\n"
                f"📊 Total: {total}\n"
                f"✅ Delivered: {success}\n"
                f"🚫 Blocked/Deleted: {blocked}\n"
                f"❌ Failed: {failed}"
            )
