# openCRM-code

The **code leg** of the `opencrm` project: the implementation and its
tests. The requirements it implements live in
[`opensoft/openCRM-spec`](https://github.com/opensoft/openCRM-spec).

**Clone the assembly root, not this repository.** This leg is mounted as a
submodule at `code/` inside
[`opensoft/openCRM`](https://github.com/opensoft/openCRM), which
is what pins the commit of this repository that the project currently is:

```sh
git clone --recurse-submodules https://github.com/opensoft/openCRM.git
cd openCRM
make bootstrap
```

Working here directly is fine — it is an ordinary repository with an ordinary
branch. What advancing this leg does NOT do is advance the project: that is a
commit in the assembly root moving the gitlink, `contracts/code-pin.yaml` and
any workflow `@<sha>` reference together.

Being the code leg confers no authority over the implementation. The split is
navigation; authority travels in grants, and a project that keeps spec and
code in one repository is reviewed identically.

Topic: `xf-project-opencrm`.

## License

This repository is licensed under the [GNU Affero General Public License v3.0](LICENSE). It is the destination for the planned [Frappe CRM](https://github.com/frappe/crm) downstream fork. The fork retains its upstream license and notices.
