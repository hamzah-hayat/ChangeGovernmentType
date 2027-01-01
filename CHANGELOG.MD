# 1.3.0
By Hamzah
Built for CK3 1.13.* (Basileus)

## Fixes
    - Update decisions for CK 1.13.* (pictures and decision groups)
    - Fix tribal government decisions not also changing vassal government as well

## Changes
    - Tribal decision now has cost, not effect of lost piety, so you need the 150 prestige to do it

## Features
    - Add decision to switch between Feudal and Clan, and vice versa


# 1.4.0
By Hamzah
Built for CK3 1.18.* (Crane)

## Fixes
    - Fix changing government type to Feudal/clan (Redo overrides), this fixes creation of holdings etc

## Changes
    - Change tribal decision to destroy all realm holdings and convert title provinces to tribal.
    - You gain a legend seed when converting from tribal onwards, as per vanilla effects.

## Features
    - Add option to change to Soryo government


# 1.4.1
By Hamzah
Built for CK3 1.18.* (Crane)

## Fixes
    - Whoops! Correctly set Tribal conversion effects. Forgot to test this.

## Changes
    - None

## Features
    - None


# 1.4.2
By Hamzah
Built for CK3 1.18.* (Crane)

## Fixes
    - Fix for vassals not changing government type.

## Changes
    - None

## Features
    - None

# 1.5.0

Built for CK3 1.21.2 (Florin)

## Fixes

- Limit holding changes to the deciding ruler's sub-realm. Embrace Tribalism only removes occupied non-tribal secondary holdings after the county capital becomes tribal.
- Keep mayors and clergy in their existing governments during Feudal, Clan and Sōryō reform. All other direct and indirect vassals still follow the ruler's choice.
- Create Sōryō noble families when each eligible house head adopts the government. Skip existing family titles.
- Award the legend seed once when the player confirms a reform with legends enabled. Cancelling refunds the full prestige cost.
- Explain which vassals change government and which holdings are destroyed. Use the chosen government in messages to player vassals.

## Changes

- Update the vanilla AI decisions and the player reform requirements for settlement size, innovations, faith and culture.
- Full reform now costs 500 prestige. The Feudal and Clan swaps and Embrace Tribalism still cost 150.
- Use the game's tribal holding conversion effect and the new prosperity and district rules for bonus holdings.
