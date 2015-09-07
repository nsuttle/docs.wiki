Train wreck code ( nested getters )

    a.getB().getC().getD().setEnabled(true);

Prefer

    a.enabledCD();  //replace CD with meaning in the domain