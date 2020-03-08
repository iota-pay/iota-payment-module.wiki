The Dashboard shows all important information about the iota payment module (IPM). 
It's designed for normal users to use it as an iota wallet.  

Design Rules
- KISS - keep it stupid simple
- less is more

# Setup Development

clone the code and enter the dashboard
```bash
git clone https://github.com/iota-pay/iota-payment-module
cd iota-payment-module
cd dashboard
```
install dependencies and start the development modus
```bash
npm install
npm run dev
```

This command runs the dashboard in the development of modues, which brings some nice development features.. 

The URL should appear in the logs.

In a different terminal, please execute the second example to run the IPM in the dashboard mode.
**In Directory: /iota-payment-module** 
```bash
node examples/02_express_server_with_gui+api.jspm run dev
```

And you should be able to run the dashboard with the payment module.

Attention 
You have now two different dashboards running - the default one from the IPM which runs on the same IP and the dashboard in the development modus. 

## What's used?
The IPM Dashboard is built-in VueJS

### Styles
We use Element UI, a Vue 2.0 based component library. There is a big set of components that you can use. https://element.eleme.io/#/en-US

### Admin Template
We also use an admin template with more admin components (like the menu, login, and more). Check out the [Full Demo](https://panjiachen.github.io/vue-element-admin) and [Repository](https://github.com/PanJiaChen/vue-element-admin).


## What can you do now?

Check the [issue board](https://github.com/iota-pay/iota-payment-module/issues) with a "[Dashboard](https://github.com/iota-pay/iota-payment-module/issues?q=is%3Aopen+is%3Aissue+label%3ADashboard)" label, and try to solve some. Or just give us some feedback. 

You can add the feedback or report a bug [here](https://github.com/iota-pay/iota-payment-module/issues/new). 

Thanks! 

