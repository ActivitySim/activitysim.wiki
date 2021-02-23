Example_ registered_implementations folders (e.g. example_psrc)
               with change_loc and running test example

Full data on lft installable

Summary script: trips by mode
                Needs validation PASS/FAIL criteria

By hand:
full run mp for each mpo with summaries

when we push a new version
                will ensure all registered_implementations that previous ran without future warning still work but may throw future warning
                registered_implementations that previously threw future warning may break

They have some time (like 3-6 months) to update their registered_implementation
                They could issue a pull request that changes NOTHING outside their example folder
                The test example should run without warnings
                We run the full data version elsewhere and it should pass validation
                If so, we can accept their pull request

There are non-trivial costs associated with multiple aspects of supporting a registered_implementation
                Should there be a charge for this?
                In any case, the consortium will pay somebody to do this
