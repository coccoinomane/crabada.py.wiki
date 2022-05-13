Follow these steps to migrate the bot to the new Swimmer Network chain.

# A. Migrate

1. Migrate to Swimmer both your TUS and your crabs, as explained in the [official guide](https://medium.com/@PlayCrabada/the-great-crabada-migration-bridging-info-1d8b60600303).
2. Re-create your teams on Swimmer, at the new address https://idle.crabada.com/game
3. Take note of the IDs of your new teams.

# B. Update .env

1. Update your _.env_ with the new team IDs.
2. Update your _.env_ with the new Swimmer node URI, for example `WEB3_NODE_URI="https://subnets.avax.network/swimmer/mainnet/rpc"`
3. In your _.env_, remove any `MAX_GAS` parameter you might have used in the past: the Swimmer Network currently uses a fixed gas fee, therefore there is no need of gas control parameter.

# C. Run the bot
1. Check out the pull request at https://github.com/coccoinomane/crabada.py/pull/8. **IMPORTANT**: This is still a beta, use it at your own risk!
2. Send a team mining using the bot, for example `python -m bin.mining.sendTeamsMining <your address>`.
3. The first time you reinforce on Swimmer, do it manually on the website. Successive reinforcement can be made by the bot.