const mineflayer = require('mineflayer')

const bot = mineflayer.createBot({
  host: 'PRIMOS27-2WiF.aternos.me',
  port: 19132,
  username: 'bot-afk'
})

bot.on('spawn', () => {
  bot.setControlState('forward', true)

  setTimeout(() => {
    bot.setControlState('forward', false)
  }, 3000)
})
bot.on('spawn', () => {
  async function movimentar() {
    while (true) {
      bot.setControlState('forward', true)
      await new Promise(r => setTimeout(r, 3000))

      bot.setControlState('forward', false)
      bot.setControlState('back', true)
      await new Promise(r => setTimeout(r, 3000))

      bot.setControlState('back', false)
    }
  }

  movimentar()
})
