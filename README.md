# Lectira catalog

Prepared reading editions downloaded by the Lectira app when a reader adds a book from Discover.
Each file is a JSON reading document (text, chapters and source). The app checks every download
against the SHA-256 and size in its listing.

## Sources and rights

- **Standard Ebooks** (`gatsby`, `pride`, `frankenstein`, `alice`, `sherlock`): original texts from
  [standardebooks.org](https://standardebooks.org). Believed to be in the US public domain; Standard Ebooks'
  editorial contributions are dedicated to the public domain under CC0 1.0. Publisher pages and
  illustrations are left out.
- **Project Gutenberg** (`pg-*`): texts from [gutenberg.org](https://www.gutenberg.org). Public domain in
  the USA. The full Project Gutenberg License stays attached to each text, as the license requires.
- **Wikizvor** (`hr-ws-*`): 83 Croatian works by authors who died by 1945, transcribed by the contributors of
  [Wikizvor, the Croatian Wikisource](https://hr.wikisource.org). The transcriptions and these prepared files are
  shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Each file names its source page.
  Changes: page navigation, editors' notes and verse numbers are left out, chapters are joined, and vandalism found
  on a few pages is undone by using an earlier revision. The authors' words are not modernised.

## Releases

- `catalog-v1`: 15 English editions.
- `catalog-hr-v1`: 83 Croatian works.
- `catalog-index-v1`: the listing the app refreshes once a day.
- `gutenberg-index-v1`: the Project Gutenberg listing.

These works may still be under copyright outside the United States. Check the laws of your country
before using them.
