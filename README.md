import discord
from discord.ext import commands
import asyncio

# ===== INTENTS =====
intents = discord.Intents.default()
intents.message_content = True
intents.guilds = True

# ===== BOT =====
bot = commands.Bot(command_prefix="!", intents=intents)

INVITE_LINK = "https://discord.gg/UPq2gd3bhk"

@bot.event
async def on_ready():
    print(f"Bot conectado como {bot.user}")

# ===== COMANDO =====
# uso: !raid 3 teste
@bot.command()
@commands.has_permissions(administrator=True)
async def raid(ctx, quantidade: int, *, nome: str):

    if quantidade < 1 or quantidade > 10:
        await ctx.send("Quantidade inválida (1–10)")
        return

    await ctx.send(f"Criando {quantidade} canais...")

    criados = 0
    for _ in range(quantidade):
        try:
            canal = await ctx.guild.create_text_channel(
                nome.lower().replace(" ", "-")
            )
            # envia o link no canal criado
            await canal.send(INVITE_LINK)

            criados += 1
            await asyncio.sleep(0.5)

        except Exception as e:
            print(e)
            await ctx.send("Erro ao criar canal (verifique permissões ou limite).")
            break

    await ctx.send(f"Finalizado: {criados} canais criados.")


CANAL_AVISOS = 1469846479559721054

@bot.command()
@commands.has_permissions(administrator=True)
async def aviso(ctx, membro: discord.Member, *, motivo=None):

    await ctx.message.delete()

    if motivo is None:
        motivo = "Sem motivo informado."

    canal = bot.get_channel(CANAL_AVISOS)

    embed = discord.Embed(
        title="🚨 AVISO OFICIAL 🚨",
        description=f"{membro.mention} recebeu um aviso da staff.",
        color=discord.Color.red()
    )

    embed.add_field(
        name="📌 Motivo",
        value=f"```{motivo}```",
        inline=False
    )

    embed.add_field(
        name="👮 Staff Responsável",
        value=ctx.author.mention,
        inline=False
    )

    embed.set_thumbnail(url=membro.avatar.url)

    embed.set_footer(
        text=f"{ctx.guild.name} • Sistema de Moderação"
    )

    await canal.send(embed=embed)




CHAT = 1445958044537327709


@bot.command()
async def chamar(ctx):

    embed = discord.Embed(
        title="🤖 Sistema Online",
        description="Ao seu dispor, chefe.",
        color=discord.Color.blue()
    )

    await ctx.send(embed=embed)



