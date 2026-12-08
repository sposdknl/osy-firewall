Vagrant.configure("2") do |config|
  config.vm.box = "sposdk/osy-firewall"
  config.vm.box_url = File.expand_path("firewall.json", __dir__)
  config.vm.box_version = "2.9.3"
  config.vm.communicator = "none"
  config.vm.synced_folder ".", "/vagrant", disabled: true

  config.vm.network "forwarded_port", guest: 443, host: 8443,
    host_ip: "127.0.0.1", id: "webgui"
  config.vm.network "forwarded_port", guest: 22, host: 2222,
    id: "ssh", disabled: true
  config.vm.network "private_network", auto_config: false,
    virtualbox__intnet: "intnet", virtualbox__adapter: 2,
    virtualbox__nic_type: "82540EM"

  config.vm.provider "virtualbox" do |vb|
    vb.gui = true
    vb.check_guest_additions = false
    vb.default_nic_type = "82540EM"
  end
end
