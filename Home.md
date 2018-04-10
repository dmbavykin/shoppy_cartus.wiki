For generating config file

``` rails generate shoppy_cartus:install shoppy_cartus ```
Set your user class name

```ruby
config.user_class = 'User'
```

Set your product class name

```ruby
config.product_class = 'Book'
```

Set those relations in your user class

```ruby
has_many :credit_cards, class_name: 'ShoppyCartus::CreditCard'
has_many :orders, class_name: 'ShoppyCartus::Order'
```

[Demo](https://bookstore-bavykin.herokuapp.com/)

[Github demo](https://github.com/6aBblKuH/bookstore/tree/shoppy_cartus)