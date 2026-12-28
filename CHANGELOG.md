### Unreleased

### 3.0.3

* Keep the minus sign of an amount like `-$19.00` on the same line as the amount when text wraps

### 3.0.2

* Fix negative and out-of-range `column_widths` hash keys on tables #47 - @dhyabi2

### 3.0.1

* Fix quadratic backtracking in the inline format tag regex on Ruby < 3.2 #46 - @p-w

### 3.0.0

* Replace Prawn with a built-in, pure Ruby PDF generator. Receipts no longer has any gem dependencies.
* Embed the Inter font by default, adding Unicode support (Latin, Greek, Cyrillic) without configuring a custom font
* Custom fonts must be TrueType (`.ttf`) files; only used characters are embedded
* **Breaking:** Receipts objects inherit from `Receipts::PDF::Document` instead of `Prawn::Document`. Custom content using Prawn APIs beyond `text`, `image`, `table`, `move_down`/`move_up`, `font`, `font_size`, `bounds` and `start_new_page` needs updating.
* **Breaking:** Table cells no longer accept Prawn's `overflow:` option. Rows always grow to fit their content, so remove `overflow:` from any custom `cell_style`.

### 2.4.0

* Add `display: []` for configuring company details that are rendered #38 - @excid3

```ruby
r = Receipts::Receipt.new(
  company: {
    name: "Example, LLC",
    address: "123 Fake Street\nNew York City, NY 10012",
    phone: "(555) 867-5309",
    email: "support@example.com",
    iban: "123456789",
    logo: File.expand_path("./examples/images/logo.png"),
    display: [:address, :phone, :email, :iban]
  },
  # ...
)
```

* Fix Prawn docs link in README #36 - @ocarreterom

### 2.3.0

* Add `column_widths:` option to specify line item column widths #35

### 2.2.0

* Allow specifiying other page sizes - @excid3
* Add `logo_height:` option to specify the height of the logo image

### 2.1.0

* Add `Receipts.default_font` - @excid3

### 2.0.0

* New, consistent layouts between Receipts, Invoices, and Statements - @excid3
* PDFs can now be completely customized - @excid3
* Add line_items to Receipts - @excid3

### 1.1.2

* Update design to give more room for longer product names, addresses, etc - @excid3

### 1.1.1

* [FIX] Use `URI.parse().open` instead - @excid3 @reckerswartz
* Add I18n notes to the readme - @excid3 @reckerswartz
* Add standardrb formatting - @excid3
* Add GitHub Actions for standardrb and tests - @excid3

### 1.1.0

* [NEW] Add Statements - @anquinn

### 1.0.3

* [FIX] Fixes typo introduced in 1.0.2

### 1.0.2

* [NEW] Add ability to specify file-like objects for logo

### 1.0.1

* [FIX] Make tables full width

### 1.0.0

* [NEW] Invoices!
