## Built-in policies

Type coercions (the `type` method) and validations (the `validate` method) are all _policies_.

Paradocs ships with a number of built-in policies.

### :string

Calls `:to_s` on the value

```ruby
field(:title).type(:string)
```

### :integer

Calls `:to_i` on the value

```ruby
field(:age).type(:integer)
```

### :number

Calls `:to_f` on the value

```ruby
field(:price).type(:number)
```

### :boolean

Returns `true` or `false` (`nil` is converted to `false`).

```ruby
field(:published).type(:boolean)
```

### :datetime

Attempts parsing value with [Datetime.parse](http://ruby-doc.org/stdlib-2.3.1/libdoc/date/rdoc/DateTime.html#method-c-parse). If invalid, the error will be added to the output's `errors` object.

```ruby
field(:expires_on).type(:datetime)
```

### :format

Check value against custom regexp

```ruby
field(:salutation).policy(:format, /^Mr\/s/)
# optional custom error message
field(:salutation).policy(:format, /^Mr\/s\./, "must start with Mr/s.")
```

### :email

```ruby
field(:business_email).policy(:email)
```

### :required

Check that the key exists in the input.

```ruby
field(:name).required

# same as
field(:name).policy(:required)
```

Note that _required_ does not validate that the value is not empty. Use _present_ for that.

### :present

Check that the key exists and the value is not blank.

```ruby
field(:name).present

# same as
field(:name).policy(:present)
```

If the value is a `String`, it validates that it's not blank. If an `Array`, it checks that it's not empty. Otherwise it checks that the value is not `nil`.

### :declared

Check that a key exists in the input, or stop any further validations otherwise.
This is useful when chained to other validations. For example:

```ruby
field(:name).declared.present
```

The example above will check that the value is not empty, but only if the key exists. If the key doesn't exist no validations will run.

### :gt

Validate that the value is greater than a number

```ruby
field(:age).policy(:gt, 21)
```

### :lt

Validate that the value is less than a number

```ruby
field(:age).policy(:lt, 21)
```

### :options

Pass allowed values for a field

```ruby
field(:status).options(["draft", "published"])

# Same as
field(:status).policy(:options, ["draft", "published"])
```

### :length

Specify value's length constraints
 - `min:` - The attribute cannot have less than the specified length.
 - `max`  - The attribute cannot have more than the specified length.
 - `eq`   - The attribute should be exactly equal to the specified length.

```ruby
field(:name).length(min: 5, max: 25)
field(:name).length(eq: 10)
```

### :split

Split comma-separated string values into an array.
Useful for parsing comma-separated query-string parameters.

```ruby
field(:status).policy(:split) # turns "pending,confirmed" into ["pending", "confirmed"]
```