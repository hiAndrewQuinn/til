---
title: Passphrases that let you mess up a little
date: 2026-12-27
tags:
- security
- data-structures-and-algorithms
---

<div id="typos">
<style>
@scope (#typos) {
:scope { margin: 1em 0; font-family: var(--font-body); color: var(--text); }
:scope label { display: block; font: bold 1rem/1.3 var(--font-heading); color: var(--heading); }
:scope textarea, :scope button {
  border: 1px solid var(--rule);
  border-radius: 0;
  box-shadow: none;
}
:scope textarea {
  display: block;
  box-sizing: border-box;
  width: 100%;
  margin: .25rem 0 .65rem;
  padding: .4rem .55rem;
  font: 1rem/1.5 var(--font-mono);
  color: var(--text);
  background: var(--bg);
  resize: vertical;
}
:scope textarea[readonly] { background: var(--code-bg); border-color: var(--rule-soft); }
:scope button {
  padding: .45rem .8rem;
  font: bold 1rem/1.4 var(--font-heading);
  background: var(--heading);
  color: var(--bg);
  cursor: pointer;
}
:scope button:hover { background: var(--link); }
:scope button:disabled { background: var(--dim); cursor: wait; }
:scope :focus-visible { outline: 2px solid var(--link); outline-offset: 2px; }
:scope output { display: block; margin-top: .5rem; color: var(--dim); overflow-wrap: anywhere; }
:scope .repair { font: 1rem/1.8 var(--font-mono); color: var(--text); }
:scope .repair > span { display: inline-block; max-width: 100%; }
:scope mark {
  display: inline-block;
  vertical-align: bottom;
  overflow: hidden;
  color: var(--bg);
  background: var(--link);
}
:scope mark.wrong { background: var(--heading); text-decoration: line-through; }
:scope .packet { width: 10%; height: 3px; background: var(--link); }
}
</style>
<label>Generated passphrase<textarea rows="2" readonly></textarea></label>
<label>Your attempt<textarea rows="2" maxlength="150" autocomplete="off" autocapitalize="off" spellcheck="false"></textarea></label>
<button type="button">Check password</button>
<output aria-live='polite'></output>
<noscript>Enable JavaScript to try the demo.</noscript>
</div>


How is this possible?
The trick is inherent to [EFF's second short wordlist](https://www.eff.org/deeplinks/2016/07/new-wordlists-random-passphrases)
([exact `.txt`](https://www.eff.org/files/2016/09/08/eff_short_wordlist_2_0.txt)).
Quoth the EFF:

>All words are at least an [edit distance](https://en.wikipedia.org/wiki/Edit_distance) of 3 apart. This means that **future software could correct any single typo** [without losing entropy] in the user's passphrase.

Say I pick {{< z `two` `\text{rhyme, rhino}` >}} words at random from the list, like "rhyme" and "rhino".
They're {{< z `three` `\begin{aligned}&\text{rhyme}\to\text{rhime}\\&\to\text{rhine}\to\text{rhino}\end{aligned}` >}} edits apart.[^edit] So even if I finger-roll "rhime", "rhme"
or "rhxme", a client using EFF Shortlist #2 will always correct my
{{< z `one` `\text{One substitution, deletion or insertion}` >}} typo to "rhyme" instead of "rhino".

[^edit]: An edit is any one of the following.

    1. Inserting a new character.
    2. Deleting an existing character.
    3. Substituting one character for another.

It's like living {{< z `three` `2\times1+1=3\text{ blocks for a unique correction}` >}} blocks away from your friend in Chicago. Walk
{{< z `one` `3-1=2\text{ blocks or more to his place}` >}} block in any direction and you're still closer to your own apartment
than to his.
Although, Chicago only has {{< z `two` `\text{North–south and east–west}` >}} dimensions, and the intersection outside
"rhyme" has more like... {{< z `140` `\begin{aligned} & 151 + 125 + 5 = 281 \text{ neighbors} \\ & 281 / 2 = 140.5 \approx 140 \text{ axes} \end{aligned}` >}}.[^chicago]

[^chicago]: What I mean is, in Chicago you can leave your apartment and walk north,
    south, east or west. {{< z `Two` `4\text{ directions}/2\text{ axes}=2` >}} directions per axis. From "rhyme", sticking to
    lowercase English letters, you can get to
    {{< z `300` `\begin{aligned} & 6 \times 26 - 5 = 151 \text{ insertions} \\ & 5 \times 25 = 125 \text{ substitutions} \\ & 5 \text{ deletions} \\ & 151 + 125 + 5 = 281 \approx 300 \end{aligned}` >}} different strings in {{< z `one` `\text{Edit distance}=1` >}} step.
    The analogy breaks down as soon as you move. Your new intersection
    might have a different number of streets.

    (Why subtract {{< z `five` `1\text{ duplicate per letter}\times 5` >}} when counting insertions? Try inserting an "r"
    just before the "r" in "rhyme". Now try inserting it just after.
    Either way you get "rrhyme". Same goes for the other {{< z `four` `5-1=4\quad\text{h, y, m, e}` >}} letters.)

---

Doesn't fixing typos *inside the password itself* make it less secure,
though? Surprisingly, not really. There are {{< z `two` `\text{List known or unknown}` >}} scenarios you need to consider.

1. Suppose the attacker knows you're using EFF Shortlist #2. Maybe
   they poked around in the JavaScript in their browser and realized
   it quietly fixes typos in passwords that look like yours. Each word
   you pick at random from the list still gives you
   {{< z `10` `\log_2(1{,}295) = 10.3387\ldots \approx 10` >}} bits of entropy.[^seven]
   Fixing typos doesn't help a program like [hashcat](https://hashcat.net/hashcat/)
   guess which words you used. The only time I can see it helping at
   the margin is if the hacker is sitting there typing in guesses by
   hand. And when would *that* happen? Maybe they're at your laptop
   trying to guess your LUKS passphrase or something, and you've
   built the same typo correction into the unlock prompt.
2. Now suppose they *don't* know. Then they're guessing blind against
   a password that's {{< z `60` `\begin{aligned} & 9{,}477 \text{ letters in } 1{,}295 \text{ words} \\ & 7 \times \frac{9{,}477}{1{,}295} + 6 \text{ hyphens} \\ & = 57.22\ldots \approx 60 \end{aligned}` >}} characters long on average.
   If they don't even suspect you're using a *passphrase* and start
   guessing one character at a time, they're looking at a search space
   of {{< z `300` `60 \log_2(27) = 285.29\ldots \approx 300` >}} bits.[^blind]

[^seven]: I left "yo-yo" out of the generator because I'm using hyphens
    to separate the words. That leaves {{< z `1,300` `6^4-1=1{,}295\approx1{,}300` >}} choices each time. {{< z `Seven` `\text{Seven words separated by six hyphens}` >}}
    independent, equally likely draws give you
    {{< z `70` `7 \log_2(1{,}295) = 72.37\ldots \approx 70` >}} bits of entropy.
    Suppose you could try {{< z `a billion` `10^9\text{ guesses per second, assumed}` >}} different passphrases a second.
    On average you'd find mine in
    {{< z `100,000 years` `\begin{aligned} & \frac{1{,}295^7 + 1}{2 \times 10^9 \times 31{,}557{,}600} \\ & = 96{,}773.04\ldots \text{ years} \\ & \approx 100{,}000 \text{ years} \end{aligned}` >}}.
    I picked that speed to make the arithmetic easy. It's not a benchmark.

[^blind]: Give them the length for free. Say it's exactly {{< z `60` `\text{Fixed for this example at }60` >}} characters.
    Give them the alphabet too. Just {{< z `26` `\text{English letters a through z}` >}} lowercase letters and a hyphen.
    That's {{< z `27` `26+1=27` >}} choices in each slot if they treat the characters
    as independent. But look at the first {{< z `two` `27^2=729\text{ possible prefixes}` >}} slots. How many words
    on the list start with "zz"? The moment they try whole words,
    they can skip huge chunks of that search. My passphrase still has
    the same entropy it had in the first scenario.

---

How many sites actually do this?

[A 2023 study presented at USENIX Security](https://www.usenix.org/system/files/usenixsecurity23-al-roomi.pdf#page=12) saw
researchers test mistyped passwords on {{< z `20,000` `20{,}357\approx20{,}000` >}} domains.
About {{< z `one in 75` `20{,}357 / 273 = 74.567\ldots \approx 75` >}}
accepted some form of typo. 
Pinterest, for example, 
let you get the case of the first letter wrong, flip the case of
every letter, or accidentally type an extra character at the end.

But how many did anything with the
mathematically elegant Shortlist #2? ... The researchers didn't test for that.
So we can assume adoption is somewhat lagging, as is often the case with
cutting edge security research from 2016.

It is surprising how much active password fudging goes on, however.
Even [NIST's password guidelines](https://pages.nist.gov/800-63-4/sp800-63b.html#passwordver)
give sites some leeway here: Trimming spaces off
either end of a password, provided it still meets the minimum length
and the change doesn't significantly reduce its complexity, is OK by them.

Perhaps the real reason this never took off is simply because most passwords, most of
the time, are keyed in these days by password managers anyway.
(My favorite is [KeePassXC](https://keepassxc.org/), at least for personal use.)
But not all passwords, right? Most of us still have to type in a password to get into
our Bitwarden or 1Password vault every now and then. And what about the LUKS example?
I probably fat finger something in there at least one in three or four times I try it.

Who actually uses EFF Shortlist #2? Well, Microsoft tried:
Set `PasswordComplexity` to `8` in [Windows LAPS](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-concepts-passwords-passphrases#passphrase-word-lists)
and Windows will generate local administrator passphrases using what
Microsoft calls "Short words with unique prefixes".
(The "unique prefixes" bit is [EFF's other clever idea](https://www.eff.org/deeplinks/2016/07/new-wordlists-random-passphrases).)
When I diffed [Microsoft's copy](https://go.microsoft.com/fwlink/?linkid=2255471)
it against the EFF's.[^laps] They swapped out {{< z `10` `1{,}296-1{,}286=10` >}} words.
and break prefix uniqueness, which sucks for people who want to tab complete their
passwords, but they actually *did* keep the minimum-3 edit distance.
Wow! But somehow I don't get the sense that Microsoft is autorepairing local admin
typos under the hood.

[^laps]: Microsoft's docs say 1,276. The downloadable file lists
    {{< z `1,300` `1{,}296\approx1{,}300` >}} distinct words. I counted
    {{< z `five` `1{,}296-1{,}291=5` >}} pairs sharing a prefix in that file.
    The others are "earlobe" and "earwax", "office" and "official",
    "profit" and "propeller", and "steak" and "steamboat".

<script>
(() => {
  // Keep the spelling published in EFF Shortlist #2.
  const eff5256 = "racoon"; // codespell:ignore racoon
  const words = `aardvark abandoned abbreviate abdomen abhorrence abiding abnormal abrasion absorbing abundant
abyss academy accountant acetone achiness acid acoustics acquire acrobat actress acuteness
aerosol aesthetic affidavit afloat afraid aftershave again agency aggressor aghast agitate
agnostic agonizing agreeing aidless aimlessly ajar alarmclock albatross alchemy alfalfa algae
aliens alkaline almanac alongside alphabet already also altitude aluminum always amazingly
ambulance amendment amiable ammunition amnesty amoeba amplifier amuser anagram anchor android
anesthesia angelfish animal anklet announcer anonymous answer antelope anxiety anyplace aorta
apartment apnea apostrophe apple apricot aquamarine arachnid arbitrate ardently arena argument
aristocrat armchair aromatic arrowhead arsonist artichoke asbestos ascend aseptic ashamed
asinine asleep asocial asparagus astronaut asymmetric atlas atmosphere atom atrocious attic
atypical auctioneer auditorium augmented auspicious automobile auxiliary avalanche avenue
aviator avocado awareness awhile awkward awning awoke axially azalea babbling backpack badass
bagpipe bakery balancing bamboo banana barracuda basket bathrobe bazooka blade blender blimp
blouse blurred boatyard bobcat body bogusness bohemian boiler bonnet boots borough bossiness
bottle bouquet boxlike breath briefcase broom brushes bubblegum buckle buddhist buffalo
bullfrog bunny busboy buzzard cabin cactus cadillac cafeteria cage cahoots cajoling cakewalk
calculator camera canister capsule carrot cashew cathedral caucasian caviar ceasefire cedar
celery cement census ceramics cesspool chalkboard cheesecake chimney chlorine chopsticks chrome
chute cilantro cinnamon circle cityscape civilian clay clergyman clipboard clock clubhouse
coathanger cobweb coconut codeword coexistent coffeecake cognitive cohabitate collarbone
computer confetti copier cornea cosmetics cotton couch coverless coyote coziness crawfish
crewmember crib croissant crumble crystal cubical cucumber cuddly cufflink cuisine culprit cup
curry cushion cuticle cybernetic cyclist cylinder cymbal cynicism cypress cytoplasm dachshund
daffodil dagger dairy dalmatian dandelion dartboard dastardly datebook daughter dawn daytime
dazzler dealer debris decal dedicate deepness defrost degree dehydrator deliverer democrat
dentist deodorant depot deranged desktop detergent device dexterity diamond dibs dictionary
diffuser digit dilated dimple dinnerware dioxide diploma directory dishcloth ditto dividers
dizziness doctor dodge doll dominoes donut doorstep dorsal double downstairs dozed drainpipe
dresser driftwood droppings drum dryer dubiously duckling duffel dugout dumpster duplex durable
dustpan dutiful duvet dwarfism dwelling dwindling dynamite dyslexia eagerness earlobe easel
eavesdrop ebook eccentric echoless eclipse ecosystem ecstasy edged editor educator eelworm
eerie effects eggnog egomaniac ejection elastic elbow elderly elephant elfishly eliminator elk
elliptical elongated elsewhere elusive elves emancipate embroidery emcee emerald emission
emoticon emperor emulate enactment enchilada endorphin energy enforcer engine enhance enigmatic
enjoyably enlarged enormous enquirer enrollment ensemble entryway enunciate envoy enzyme
epidemic equipment erasable ergonomic erratic eruption escalator eskimo esophagus espresso
essay estrogen etching eternal ethics etiquette eucalyptus eulogy euphemism euthanize
evacuation evergreen evidence evolution exam excerpt exerciser exfoliate exhale exist exorcist
explode exquisite exterior exuberant fabric factory faded failsafe falcon family fanfare fasten
faucet favorite feasibly february federal feedback feigned feline femur fence ferret festival
fettuccine feudalist feverish fiberglass fictitious fiddle figurine fillet finalist fiscally
fixture flashlight fleshiness flight florist flypaper foamless focus foggy folksong fondue
footpath fossil fountain fox fragment freeway fridge frosting fruit fryingpan gadget gainfully
gallstone gamekeeper gangway garlic gaslight gathering gauntlet gearbox gecko gem generator
geographer gerbil gesture getaway geyser ghoulishly gibberish giddiness giftshop gigabyte
gimmick giraffe giveaway gizmo glasses gleeful glisten glove glucose glycerin gnarly gnomish
goatskin goggles goldfish gong gooey gorgeous gosling gothic gourmet governor grape greyhound
grill groundhog grumbling guacamole guerrilla guitar gullible gumdrop gurgling gusto gutless
gymnast gynecology gyration habitat hacking haggard haiku halogen hamburger handgun happiness
hardhat hastily hatchling haughty hazelnut headband hedgehog hefty heinously helmet hemoglobin
henceforth herbs hesitation hexagon hubcap huddling huff hugeness hullabaloo human hunter
hurricane hushing hyacinth hybrid hydrant hygienist hypnotist ibuprofen icepack icing iconic
identical idiocy idly igloo ignition iguana illuminate imaging imbecile imitator immigrant
imprint iodine ionosphere ipad iphone iridescent irksome iron irrigation island isotope
issueless italicize itemizer itinerary itunes ivory jabbering jackrabbit jaguar jailhouse
jalapeno jamboree janitor jarring jasmine jaundice jawbreaker jaywalker jazz jealous jeep jelly
jeopardize jersey jetski jezebel jiffy jigsaw jingling jobholder jockstrap jogging john
joinable jokingly journal jovial joystick jubilant judiciary juggle juice jujitsu jukebox
jumpiness junkyard juror justifying juvenile kabob kamikaze kangaroo karate kayak keepsake
kennel kerosene ketchup khaki kickstand kilogram kimono kingdom kiosk kissing kite kleenex
knapsack kneecap knickers koala krypton laboratory ladder lakefront lantern laptop laryngitis
lasagna latch laundry lavender laxative lazybones lecturer leftover leggings leisure lemon
length leopard leprechaun lettuce leukemia levers lewdness liability library licorice lifeboat
lightbulb likewise lilac limousine lint lioness lipstick liquid listless litter liverwurst
lizard llama luau lubricant lucidity ludicrous luggage lukewarm lullaby lumberjack lunchbox
luridness luscious luxurious lyrics macaroni maestro magazine mahogany maimed majority makeover
malformed mammal mango mapmaker marbles massager matchstick maverick maximum mayonnaise moaning
mobilize moccasin modify moisture molecule momentum monastery moonshine mortuary mosquito
motorcycle mousetrap movie mower mozzarella muckiness mudflow mugshot mule mummy mundane muppet
mural mustard mutation myriad myspace myth nail namesake nanosecond napkin narrator nastiness
natives nautically navigate nearest nebula nectar nefarious negotiator neither nemesis
neoliberal nephew nervously nest netting neuron nevermore nextdoor nicotine niece nimbleness
nintendo nirvana nuclear nugget nuisance nullify numbing nuptials nursery nutcracker nylon
oasis oat obediently obituary object obliterate obnoxious observer obtain obvious occupation
oceanic octopus ocular office oftentimes oiliness ointment older olympics omissible omnivorous
oncoming onion onlooker onstage onward onyx oomph opaquely opera opium opossum opponent optical
opulently oscillator osmosis ostrich otherwise ought outhouse ovation oven owlish oxford
oxidize oxygen oyster ozone pacemaker padlock pageant pajamas palm pamphlet pantyhose paprika
parakeet passport patio pauper pavement payphone pebble peculiarly pedometer pegboard pelican
penguin peony pepperoni peroxide pesticide petroleum pewter pharmacy pheasant phonebook
phrasing physician plank pledge plotted plug plywood pneumonia podiatrist poetic pogo poison
poking policeman poncho popcorn porcupine postcard poultry powerboat prairie pretzel princess
propeller prune pry pseudo psychopath publisher pucker pueblo pulley pumpkin punchbowl puppy
purse pushup putt puzzle pyramid python quarters quesadilla quilt quote ${eff5256} radish ragweed
railroad rampantly rancidity rarity raspberry ravishing rearrange rebuilt receipt reentry
refinery register rehydrate reimburse rejoicing rekindle relic remote renovator reopen reporter
request rerun reservoir retriever reunion revolver rewrite rhapsody rhetoric rhino rhubarb
rhyme ribbon riches ridden rigidness rimmed riptide riskily ritzy riverboat roamer robe rocket
romancer ropelike rotisserie roundtable royal rubber rudderless rugby ruined rulebook rummage
running rupture rustproof sabotage sacrifice saddlebag saffron sainthood saltshaker samurai
sandworm sapphire sardine sassy satchel sauna savage saxophone scarf scenario schoolbook
scientist scooter scrapbook sculpture scythe secretary sedative segregator seismology selected
semicolon senator septum sequence serpent sesame settler severely shack shelf shirt shovel
shrimp shuttle shyness siamese sibling siesta silicon simmering singles sisterhood sitcom
sixfold sizable skateboard skeleton skies skulk skylight slapping sled slingshot sloth
slumbering smartphone smelliness smitten smokestack smudge snapshot sneezing sniff snowsuit
snugness speakers sphinx spider splashing sponge sprout spur spyglass squirrel statue steamboat
stingray stopwatch strawberry student stylus suave subway suction suds suffocate sugar suitcase
sulphur superstore surfer sushi swan sweatshirt swimwear sword sycamore syllable symphony
synagogue syringes systemize tablespoon taco tadpole taekwondo tagalong takeout tallness tamale
tanned tapestry tarantula tastebud tattoo tavern thaw theater thimble thorn throat thumb
thwarting tiara tidbit tiebreaker tiger timid tinsel tiptoeing tirade tissue tractor tree
tripod trousers trucks tryout tubeless tuesday tugboat tulip tumbleweed tupperware turtle tusk
tutorial tuxedo tweezers twins tyrannical ultrasound umbrella umpire unarmored unbuttoned uncle
underwear unevenness unflavored ungloved unhinge unicycle unjustly unknown unlocking unmarked
unnoticed unopened unpaved unquenched unroll unscrewing untied unusual unveiled unwrinkled
unyielding unzip upbeat upcountry update upfront upgrade upholstery upkeep upload uppercut
upright upstairs uptown upwind uranium urban urchin urethane urgent urologist username usher
utensil utility utmost utopia utterance vacuum vagrancy valuables vanquished vaporizer varied
vaseline vegetable vehicle velcro vendor vertebrae vestibule veteran vexingly vicinity
videogame viewfinder vigilante village vinegar violin viperfish virus visor vitamins vivacious
vixen vocalist vogue voicemail volleyball voucher voyage vulnerable waffle wagon wakeup walrus
wanderer wasp water waving wheat whisper wholesaler wick widow wielder wifeless wikipedia
wildcat windmill wipeout wired wishbone wizardry wobbliness wolverine womb woolworker
workbasket wound wrangle wreckage wristwatch wrongdoing xerox xylophone yacht yahoo yard
yearbook yesterday yiddish yield yodel yogurt yuppie zealot zebra zeppelin zestfully zigzagged
zillion zipping zirconium zodiac zombie zookeeper zucchini`.split(/\s+/);
  const demo = document.querySelector('#typos');
  const [original, attempt] = demo.querySelectorAll('textarea');
  const button = demo.querySelector('button');
  const status = demo.querySelector('output');
  function pick(items) {
    const n = new Uint32Array(1);
    do crypto.getRandomValues(n);
    while (n[0] >= Math.floor(2 ** 32 / items.length) * items.length);
    return items[n[0] % items.length];
  }
  function typo(word) {
    const letter = pick(word);
    const row = ['qwertyuiop','asdfghjkl','zxcvbnm'].find(r => r.includes(letter));
    const i = row.indexOf(letter);
    const neighbor = pick([row[i-1], row[i+1]].filter(Boolean));
    return word.replace(letter, pick(['', letter + letter, neighbor]));
  }
  function close(a, b) {
    if (a.length > b.length) return close(b, a);
    if (b.length - a.length > 1) return false;
    let i = 0;
    while (i < a.length && a[i] === b[i]) i++;
    return a.slice(i + Number(a.length === b.length)) === b.slice(i + 1);
  }
  async function repair(span, word, step, index, reduced) {
    const typed = span.textContent;
    if (typed === word) return;
    let pos = 0;
    while (typed[pos] === word[pos]) pos++;
    const old = typed.length >= word.length ? typed[pos] : '';
    const next = typed.length <= word.length ? word[pos] : '';
    const action = !old ? 'Insert ' + next : !next ? 'Delete ' + old : old + ' → ' + next;
    step.textContent = 'Word ' + index + ' · ' + action + ' · Edit distance 1 → 0';
    const letter = document.createElement('mark');
    span.replaceChildren(word.slice(0, pos), letter, word.slice(pos + next.length));
    if (old && !reduced) {
      letter.className = 'wrong';
      letter.textContent = old;
      await letter.animate([
        { width:'1ch', opacity:1, offset:0.45 },
        { width:next ? '1ch' : '0ch', opacity:0, transform:'translateY(-.6em)' }
      ], 260).finished;
    }
    if (next) {
      letter.className = '';
      letter.textContent = next;
      if (!reduced) await letter.animate([
        { width:old ? '1ch' : '0ch', opacity:0, transform:'translateY(.6em)' },
        { width:'1ch', opacity:1, transform:'translateY(0)' }
      ], {duration:270, easing:'ease-out'}).finished;
    } else {
      letter.remove();
    }
  }
  const phrase = Array.from({length:7}, () => pick(words));
  original.value = phrase.join('-');
  attempt.value = phrase.map(typo).join('-');
  function fit() {
    for (const field of [original, attempt]) {
      field.style.height = 'auto';
      field.style.height = field.scrollHeight + 2 + 'px';
    }
  }
  fit();
  document.fonts.ready.then(fit);
  window.addEventListener('resize', fit);
  attempt.oninput = () => {
    fit();
    status.textContent = 'Demo only. Nothing leaves this page.';
  };
  button.onclick = async () => {
    const parts = attempt.value.split('-');
    if (parts.length !== 7 || parts.includes('')) {
      status.textContent = 'Keep seven words separated by six hyphens.';
      return;
    }
    const reduced = matchMedia('(prefers-reduced-motion: reduce)').matches;
    const wait = ms => new Promise(resolve => setTimeout(resolve, reduced ? 0 : ms));
    button.disabled = attempt.readOnly = true;
    try {
      const line = document.createElement('div');
      line.className = 'repair';
      const step = document.createElement('div');
      status.replaceChildren(line, step);
      step.textContent = 'Browser · Looking up each word…';
      const spans = parts.map((part, i) => {
        const span = document.createElement('span');
        span.textContent = part;
        line.append(i ? '-' : '', span);
        return span;
      });
      for (const [i, span] of spans.entries()) {
        await wait(90);
        const match = words.find(word => close(parts[i], word));
        if (!match) {
          step.textContent = 'No match within one edit for word ' + (i+1) + '. Stopped here.';
          return;
        }
        await repair(span, match, step, i+1, reduced);
        parts[i] = match;
      }
      step.textContent = 'Simulation · Browser → HTTPS → Server';
      if (!reduced) {
        const packet = document.createElement('div');
        packet.className = 'packet';
        step.append(packet);
        packet.animate([{transform:'translateX(0)'},{transform:'translateX(900%)'}], 850);
      }
      await wait(850);
      step.textContent = 'Simulation · Server checks Argon2id with the stored salt…';
      await wait(950);
      step.textContent = parts.join('-') === original.value
        ? 'Password accepted. All seven words match.'
        : 'Password rejected. Valid words, different passphrase.';
    } finally {
      button.disabled = attempt.readOnly = false;
    }
  };
})();
</script>
