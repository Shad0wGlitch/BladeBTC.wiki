## An error occurred while generating your payment address. Main wallet password incorrect.

_You need to change your wallet password without special characters (Ex. BladeBTC#%£$ - BladeBTC123)_

***


## Undefined offset: 1
File: OutCommand.php
Line: 71

_Be sure to indicate the amount like /out 0.003 (this will be resolved in the next update)_

***

## How i can change the language?

_To change the language you need to edit each command._

> Also you need to change the text from these lines to reflect the new text:
> The command text is parsed using a preg_match is button text is not the some in webhook handler nothing will be handle.

                if (preg_match("/\bBalance\b/i", $text)) {
                    $telegram->getCommandBus()->handler('/balance', $updates);
                }
                elseif (preg_match("/\bInvest\b/i", $text)) {
                    $telegram->getCommandBus()->handler('/invest', $updates);
                }
                elseif (preg_match("/\bWithdraw\b/i", $text)) {
                    $telegram->getCommandBus()->handler('/withdraw', $updates);
                }
                elseif (preg_match("/\bReinvest\b/i", $text)) {
                    $telegram->getCommandBus()->handler('/reinvest', $updates);
                }
                elseif (preg_match("/\bBack\b/i", $text)) {
                    $telegram->getCommandBus()->handler('/back', $updates);
                }
                elseif (preg_match("/\bTeam\b/i", $text)) {
                    $telegram->getCommandBus()->handler('/referral', $updates);
                }
                elseif (preg_match("/\bHelp\b/i", $text)) {
                    $telegram->getCommandBus()->handler('/info', $updates);
                }

In webhookhandler file!
[Webhook Handler File](https://github.com/Shad0wGlitch/BladeBTC/blob/master/BladeBTC/BladeBTC/WebHookHandler.php)

***

## Will there be any release of BladeBTC?

_Not at the moment, BladeBTC is constantly evolving so it would be impractical to make a release with each update._