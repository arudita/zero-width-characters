<svelte:head>
    <title>Zero-Width Characters</title>
</svelte:head>

<script>
    let tab_menu = $state('encoder');

    let origin_text = $state('');
    let secret_text = $state('');
    let en_result = $state('The results will appear here');

    let msg_text = $state('');
    let de_result = $state('the results will appear here');

    const hideMessage = () => {
        en_result = encodeMessage(origin_text, secret_text);
    }

    const showMessage = () => {
        de_result = decodeMessage(msg_text);
    }

    const copyResult = () => {
        navigator.clipboard.writeText(en_result);
        alert('The encoded result has been copied to the clipboard.');
    }

    function encodeMessage(publicText, secretText) {
        const ZWSP = '\u200B';
        const ZWNJ = '\u200C';
        const ZWJ  = '\u200D';
        
        let biner = Array.from(secretText).map(char => char.charCodeAt(0).toString(2).padStart(8, '0')).join(' ');
        
        let hiddenText = Array.from(biner).map(bit => {
            if (bit === '0') return ZWSP;
            if (bit === '1') return ZWNJ;
            return ZWJ;
        }).join('');
        
        const word = publicText.split(' ');
        word[0] = word[0] + hiddenText; 
        
        return word.join(' ');
    }

    function decodeMessage(lockedText) {
        const ZWSP = '\u200B';
        const ZWNJ = '\u200C';
        const ZWJ  = '\u200D';
        
        let hiddenCharacter = Array.from(lockedText).filter(char => char === ZWSP || char === ZWNJ || char === ZWJ).join('');
        
        if (!hiddenCharacter) return "There is no secret message.";
        
        let biner = Array.from(hiddenCharacter).map(char => {
            if (char === ZWSP) return '0';
            if (char === ZWNJ) return '1';
            if (char === ZWJ) return ' ';
            return '';
        }).join('');
        
        let secretText = biner.split(' ').map(bin => {
            if (!bin) return '';
            return String.fromCharCode(parseInt(bin, 2));
        }).join('');

        return secretText;
    }
</script>

<main>
    <div class="w-full md:max-w-3xl mx-auto">
        <h1 class="font-extrabold text-center text-2xl text-black mb-3">Zero-Width Characters</h1>
        <p class="text-center text-base text-gray-800 leading-normal">
            A zero-width character is an invisible, non-printing symbol used in digital text. It takes up zero screen space, but computers recognize it as an actual character.
        </p>
        <div role="tablist" class="flex flex-row justify-center mt-6">
            <button role="tab" onclick={tab_menu = 'encoder'} class="{tab_menu == 'encoder' ? 'text-blue-600 border-blue-600' : 'text-gray-600 border-gray-400'} px-4 py-2 no-underline hover:text-blue-600 border-b-2 cursor-pointer">
                Encoder
            </button>
            <button role="tab" onclick={tab_menu = 'decoder'} class="{tab_menu == 'decoder' ? 'text-blue-600 border-blue-600' : 'text-gray-600 border-gray-400'} px-4 py-2 no-underline hover:text-blue-600 border-b-2 cursor-pointer">
                Decoder
            </button>
        </div>
    </div>
    <div role="tabpanel" class="mt-6">
        {#if tab_menu == 'encoder'}
        <section class="w-full md:max-w-3xl mx-auto">
            <div class="grid grid-cols-1 md:grid-cols-2 gap-5">
                <label for="origin_text">
                    <span class="md:float-start text-sm font-medium dark:text-gray-200"> Public Text </span>
                    <textarea id="origin_text" bind:value={origin_text} class="mt-1.5 w-full resize-none rounded-lg border border-gray-300 shadow-sm sm:text-sm dark:border-gray-600 dark:bg-gray-900 dark:text-white p-2.5" rows="3" placeholder="Write a something.." required></textarea>
                </label>
                <label for="secret_text">
                    <span class="md:float-end text-sm font-medium dark:text-gray-200"> Secret Message </span>
                    <textarea id="secret_text" bind:value={secret_text} class="mt-1.5 w-full resize-none rounded-lg border border-gray-300 shadow-sm sm:text-sm dark:border-gray-600 dark:bg-gray-900 dark:text-white p-2.5" rows="3" placeholder="Write a something.." required></textarea>
                </label>
            </div>
            <div class="flex flex-col justify-center items-center mt-4 space-y-2">
                <button onclick={hideMessage} type="button" class="block w-full md:w-fit rounded-lg bg-blue-600 px-6 py-2.5 text-sm font-medium text-white transition-colors hover:bg-blue-700 cursor-pointer">
                    Encode
                </button>
            </div>
            <div class="relative mt-4 block rounded-lg border-2 border-dashed border-gray-300 transition-colors hover:bg-gray-50">
                <div class="p-2.5">
                    <span class="text-center text-sm font-semibold text-black/60"> {en_result} </span>
                </div>
                <div class="flex items-center justify-end gap-2 p-1.5">
                    <button onclick={copyResult} type="button" class="rounded border border-gray-300 px-4 py-1.5 text-sm font-medium text-gray-900 shadow-sm transition-colors hover:bg-gray-100 dark:border-gray-600 dark:text-white dark:hover:bg-gray-700 cursor-pointer">
                        Copy
                    </button>
                </div>
            </div>
        </section>
        {:else if tab_menu == 'decoder'}
        <section class="w-full md:max-w-3xl mx-auto">
            <label for="msg_text">
                <span class="text-sm font-medium dark:text-gray-200"> Message </span>
                <textarea id="msg_text" bind:value={msg_text} class="mt-1.5 w-full resize-none rounded-lg border border-gray-300 shadow-sm sm:text-sm dark:border-gray-600 dark:bg-gray-900 dark:text-white p-1.5" rows="3"></textarea>
            </label>
            <div class="flex flex-col justify-center items-center mt-4 space-y-2">
                <button onclick={showMessage} type="button" class="block w-full md:w-fit rounded-lg bg-blue-600 px-6 py-2.5 text-sm font-medium text-white transition-colors hover:bg-blue-700 cursor-pointer">
                    Decode
                </button>
            </div>
            <div class="relative mt-4 block rounded-lg border-2 border-dashed border-gray-300 transition-colors hover:bg-gray-50">
                <div class="p-2.5">
                    <span class="text-center text-sm font-semibold text-black/60"> {de_result} </span>
                </div>
            </div>
        </section>
        {/if}
    </div>
</main>