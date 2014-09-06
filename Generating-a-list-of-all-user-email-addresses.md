This should probably be a wee rake task, but:

`User.pluck(:email).reject { |address| address.blank? || /@/.match(address) }.join(', ')`