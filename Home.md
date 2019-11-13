### Get a detailed rate.
<code>ccrate = CurrencyCloud::Rate.detailed :buy_currency => 'GBP',:sell_currency => 'USD',:fixed_side => 'buy',:amount => "100"
puts ccrate.client_rate
</code>

results in

<code>
C:\Ruby26-x64\bin\ruby.exe -e $stdout.sync=true;$stderr.sync=true;load($0=ARGV.shift) C:/Users/Jason/source/CurrencyCloudTradeup/populateXERates.rb
1.4081

Process finished with exit code 0
</code>

**use inspect to see the fields of the ccrate object**

<code>
ccrate = CurrencyCloud::Rate.detailed :buy_currency => 'GBP',:sell_currency => 'USD',:fixed_side => 'buy',:amount => "100"
</code>

<code>
puts ccrate.inspect
</code>

**results in**

<code>
C:\Ruby26-x64\bin\ruby.exe -e $stdout.sync=true;$stderr.sync=true;load($0=ARGV.shift) C:/Users/Jason/source/CurrencyCloudTradeup/populateXERates.rb

#<CurrencyCloud::Rate:0x34f98c4 {"settlement_cut_off_time"=>"2019-11-15T15:00:00Z", "currency_pair"=>"GBPUSD", "client_buy_currency"=>"GBP", "client_sell_currency"=>"USD", "client_buy_amount"=>"100.00", "client_sell_amount"=>"140.81", "fixed_side"=>"buy", "client_rate"=>"1.4081", "partner_rate"=>nil, "core_rate"=>"1.4081", "deposit_required"=>false, "deposit_amount"=>"0.0", "deposit_currency"=>"USD", "mid_market_rate"=>"1.4080"}>

Process finished with exit code 0
</code>

### Get multiple basic rates in one query
coming soon